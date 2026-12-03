# Hybrid TLS with NGINX and Python

Research checked **2026-12-03 UTC**. The baseline here is hybrid TLS 1.3 key establishment with `X25519MLKEM768`. It does not change certificate signatures, trust roots, or client authentication, and is not by itself a CNSA 2.0 claim. Distinguish **offered**, **negotiated on a tested connection**, and **required**.

## NGINX: use a maintained build and configure each TLS leg

Use a current, security-patched NGINX package from a maintained branch. The [upstream download page](https://nginx.org/en/download.html) listed **1.30.8 stable** and **1.31.10 mainline** on the research date; check [NGINX advisories](https://nginx.org/en/security_advisories.html) and your vendor's backports before pinning. Use a build linked to a supported TLS library with the required group: **OpenSSL 3.5.10** was the current patch on the [3.5 LTS line](https://openssl-library.org/policies/releasestrat/) ([release](https://github.com/openssl/openssl/releases/tag/openssl-3.5.10)). OpenSSL 3.5's [built-in group policy](https://github.com/openssl/openssl/blob/openssl-3.5.10/ssl/t1_lib.c#L202-L205) prefers `X25519MLKEM768` and permits classical fallback; effective provider and distro policy can differ. The system `openssl` executable can use a different library from NGINX or Python.

### Inbound: compatibility versus strict enforcement

Prefer compatibility until client coverage is known. On every default server for the relevant socket, allow TLS 1.3 and either leave `ssl_ecdh_curve auto` with no overriding `Groups` command to use effective library defaults, or explicitly offer the groups you have tested. For example, put the following inside `http` for a dedicated compatibility listener (replace all lab values):

```nginx
server {
    listen 8443 ssl default_server;
    server_name edge.lab.example;
    ssl_certificate     /etc/nginx/tls/edge-chain.pem;
    ssl_certificate_key /etc/nginx/tls/edge.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_conf_command Groups X25519MLKEM768:X25519:prime256v1;
    location = /healthz { return 200 "ok\n"; }
}
```

The explicit list permits classical fallback; putting hybrid first is not proof of selection, since peer offers and key shares matter. If replacing defaults, preserve any additional groups your clients need. For a strict canary use a **separate address/port**; set TLS 1.3 and the one allowed group on the default server as well as the named server. This example rejects unknown or absent SNI rather than serving a default certificate:

```nginx
server {
    listen 9443 ssl default_server;
    ssl_protocols TLSv1.3;
    ssl_conf_command Groups X25519MLKEM768;
    ssl_reject_handshake on;
}

server {
    listen 9443 ssl;
    server_name strict.lab.example;
    ssl_certificate     /etc/nginx/tls/strict-chain.pem;
    ssl_certificate_key /etc/nginx/tls/strict.key;
    ssl_protocols TLSv1.3;
    ssl_conf_command Groups X25519MLKEM768;
    location = /healthz { return 200 "ok\n"; }
}
```

Do not put a strict named vhost on a fallback-enabled default listener and assume SNI will enforce it. NGINX starts with the default server's configuration and creates the TLS connection before switching contexts for SNI ([virtual-server selection](https://nginx.org/en/docs/http/server_names.html#virtual_server_selection), [NGINX 1.30.8 request code](https://github.com/nginx/nginx/blob/release-1.30.8/src/http/ngx_http_request.c#L963-L1018)). OpenSSL 3.5.10 [copies groups into the connection at creation](https://github.com/openssl/openssl/blob/openssl-3.5.10/ssl/ssl_lib.c#L830-L855) and [prefers that copy](https://github.com/openssl/openssl/blob/openssl-3.5.10/ssl/t1_lib.c#L788-L820); `SSL_set_SSL_CTX()` does not replace it. Apply a consistent policy across a socket (including each IPv4/IPv6 listener), and use a separate listener for a different requirement. The HTTP `Host` header is too late to select handshake policy.

### Outbound from NGINX: verified HTTPS to the origin

Inbound directives don't affect `proxy_pass https://...`. Put this in the existing HTTPS edge server, replacing the address, DNS identity (in the origin certificate SAN), and CA bundle. `proxy_ssl_name` supplies the verification name and the SNI name when `proxy_ssl_server_name` is on; an upstream pool name or IP is not usually the certificate identity. The HTTP `Host` header is independent; set it to the value the origin expects.

```nginx
location /api/ {
    proxy_pass https://127.0.0.1:8444;
    proxy_set_header Host origin.lab.example;
    proxy_ssl_server_name on;
    proxy_ssl_name origin.lab.example;
    proxy_ssl_verify on;
    proxy_ssl_trusted_certificate /etc/nginx/tls/origin-ca.pem;
    proxy_ssl_protocols TLSv1.2 TLSv1.3;
    proxy_ssl_conf_command Groups X25519MLKEM768:X25519:prime256v1;
}
```

For **strict upstream**, replace the last two directives with `proxy_ssl_protocols TLSv1.3;` and `proxy_ssl_conf_command Groups X25519MLKEM768;`. Keep verification enabled. Set `proxy_ssl_verify_depth` if the intended chain requires it and retain `proxy_ssl_certificate` and `proxy_ssl_certificate_key` if the origin requires mTLS. By default upstream SNI and verification are both **off**. In [NGINX's proxy setup](https://github.com/nginx/nginx/blob/release-1.30.8/src/http/modules/ngx_http_proxy_module.c#L5297-L5377) the commands configure the upstream client context; the [handshake code](https://github.com/nginx/nginx/blob/release-1.30.8/src/http/ngx_http_upstream.c#L1856-L1880) checks the chain result and then the configured hostname before forwarding the request. See the [proxy directive reference](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_ssl_conf_command).

**Inheritance:** [`ssl_conf_command`](https://nginx.org/en/docs/http/ngx_http_ssl_module.html#ssl_conf_command) (`http` → `server`) and [`proxy_ssl_conf_command`](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_ssl_conf_command) (`http` → `server` → `location`) are inherited as whole lists, only when the child defines **none** of the same directive. Adding child `Options` can silently remove parent `Groups`; restate all required commands together. `Groups` is an [OpenSSL configuration command](https://docs.openssl.org/3.5/man3/SSL_CONF_cmd/), not a cipher suite. Avoid mixing explicit `ssl_ecdh_curve` or conflicting OpenSSL commands with `Groups`; NGINX applies the [inbound command list after its normal SSL setup](https://github.com/nginx/nginx/blob/release-1.30.8/src/http/modules/ngx_http_ssl_module.c#L904-L965). Don't use `DEFAULT` or optional `?` prefixes as substitutes for a strict allowlist.

**Runtime:** Run `nginx -V 2>&1`, `nginx -t`, and inspect `nginx -T` using the deployed binary, config path, and service environment. Treat the config dump as sensitive. Check build versus runtime OpenSSL, image/package provenance, and actual loaded `libssl`/`libcrypto` for dynamically linked workers (e.g. `/proc/<pid>/maps` on Linux); `openssl version -a`, `openssl list -providers`, and `openssl list -tls1_3 -tls-groups` only describe the CLI environment. A config test does not prove negotiation. For inbound request logs, a `log_format` at `http` can include `$ssl_server_name $ssl_protocol $ssl_curve $ssl_session_reused`. [`$ssl_curve`](https://nginx.org/en/docs/http/ngx_http_ssl_module.html#var_ssl_curve) is the negotiated key-exchange group (added in NGINX 1.21.5; needs OpenSSL 3.0+), not [`$ssl_curves`](https://nginx.org/en/docs/http/ngx_http_ssl_module.html#var_ssl_curves), the client offer. Unknown groups may be hex and missing values do not prove classical negotiation. This log describes **client → NGINX** only; observe the upstream handshake at the origin or with TLS instrumentation on that leg. Failed handshakes may never reach the access log.

## FastAPI: configure the process that owns the connection

[FastAPI's HTTPS deployment guide](https://fastapi.tiangolo.com/deployment/https/) describes the usual TLS termination proxy. With NGINX/ALB terminating TLS and forwarding HTTP or a Unix socket to Uvicorn, the application hop has **no TLS**; bind it privately and trust forwarded headers only from the actual proxy. Passthrough puts the policy at the origin. Re-encryption creates two separate sessions: configure and verify the proxy's client side and the origin's server side as well as the ingress side.

### Direct Uvicorn TLS or HTTPS to Uvicorn behind a proxy

[Uvicorn 0.47.0](https://github.com/Kludex/uvicorn/releases/tag/0.47.0) added the programmatic `ssl_context_factory` hook. Its [config code](https://github.com/Kludex/uvicorn/blob/0.47.0/uvicorn/config.py#L421-L458) calls `factory(config, default_factory)` and expects an `ssl.SSLContext`; the [server passes it to the event loop](https://github.com/Kludex/uvicorn/blob/0.47.0/uvicorn/server.py#L142-L180). [CPython 3.15](https://docs.python.org/3.15/library/ssl.html#ssl.SSLContext.set_groups) adds `set_groups()` with OpenSSL's group-list string syntax. Use a patched release and verify the imported `ssl` actually supports the selected group (e.g. Python 3.15 with OpenSSL 3.5). This strict lab example uses Uvicorn's default factory to preserve its certificate and verification settings:

```python
import ssl

import uvicorn


def tls_context(config, default_factory):
    context = default_factory()
    context.minimum_version = ssl.TLSVersion.TLSv1_3
    context.set_groups("X25519MLKEM768")
    return context


if __name__ == "__main__":
    uvicorn.run(
        "main:app",
        host="127.0.0.1",
        port=8444,
        ssl_certfile="/etc/uvicorn/origin-chain.pem",
        ssl_keyfile="/etc/uvicorn/origin.key",
        ssl_context_factory=tls_context,
    )
```

Supply the existing `ssl_cert_reqs=ssl.CERT_REQUIRED` and `ssl_ca_certs=...` when using mTLS; do not strip existing client authentication. For compatibility, keep the intended protocol minimum and either leave library defaults alone or use `context.set_groups("X25519MLKEM768:X25519:prime256v1")`. Do not catch a failed group configuration and start a purportedly strict listener with defaults. Use `python -c 'import ssl, uvicorn; print(uvicorn.__version__, ssl.OPENSSL_VERSION, hasattr(ssl.SSLContext, "set_groups"))'` in the deployed environment, then test the handshake. A successful setter call is not a handshake test.

**Older stacks:** CPython before 3.15 has no public `set_groups()`; older Uvicorn has no factory. Stock Uvicorn CLI certificate, TLS version and cipher flags do not select hybrid groups. `set_ciphers()` is not a group control, and `set_ecdh_curve()` is not a replacement for a TLS 1.3 group list. An older Python linked to OpenSSL 3.5 can still negotiate hybrid via effective library defaults. Prefer those defaults for a measured compatibility rollout, or terminate TLS in a supported proxy if explicit enforcement is needed. If using a service-scoped `OPENSSL_CONF` with an OpenSSL [`ssl_conf` → `system_default`](https://docs.openssl.org/3.5/man5/config/#ssl-configuration) section, merge with the existing provider and crypto policy, set it **before process startup**, and verify the exact build loads it and that applications don't override it. It can affect every new context in the process (both client and server); don't edit the global config or assume it is a safe per-listener or per-SDK knob.

### Python egress: HTTPX and AWS SDK

- **HTTPX:** pass a verified client context using [`verify=context`](https://www.python-httpx.org/advanced/ssl/) on `Client` or `AsyncClient`, before the connection pool opens. For example on 3.15: `context = ssl.create_default_context(cafile="/etc/app/partner-ca.pem")`, then `context.minimum_version = ssl.TLSVersion.TLSv1_3`, `context.set_groups("X25519MLKEM768")`, and `httpx.AsyncClient(verify=context, timeout=5.0)`. Choose the intended trust roots (e.g. `certifi.where()` to retain HTTPX's usual public roots); keep hostname verification and use the DNS name in the URL. Keep any required client certs. For fallback, use the compatibility list or effective defaults. Check proxy/environment routing; with a TLS-terminating egress proxy, verify each session independently.
- **Boto3/Botocore:** [AWS's SDK TLS guide](https://docs.aws.amazon.com/sdkref/latest/guide/pqtls-details.html) identifies standard Boto3 as relying on Python's linked OpenSSL and, on Linux, the effective OS crypto policy. [Boto3 `Session.client()`](https://docs.aws.amazon.com/boto3/latest/reference/core/session.html#boto3.session.Session.client) exposes `verify` for verification/CA trust, not an `SSLContext` or group option. Leave verification on (or supply the approved CA path); do not patch private Botocore APIs or assume an HTTPX or Uvicorn context applies. Inventory the actual transport, including CRT if selected (e.g. S3 transfer), and consult its own support matrix. Verify the actual service, region, partition, and endpoint type (including private/FIPS if applicable); [the KMS TLS guide](https://docs.aws.amazon.com/kms/latest/developerguide/pqtls.html) is service-specific, not proof for all AWS endpoints. A TLS probe to an endpoint can show capability, not what the application SDK negotiated.

## Certificate-verified canaries (lab or staging only)

Use a controlled replica of the actual path and trust configuration. On a fresh connection, separate the socket address from the DNS identity used for both SNI and hostname verification. With the [OpenSSL 3.5 client](https://docs.openssl.org/3.5/man1/openssl-s_client/):

```sh
probe() {
    openssl s_client -connect "$1" -servername "$2" -verify_hostname "$2" \
        -verify_return_error -CAfile "$3" -no-CApath -no-CAstore \
        -tls1_3 -groups "$4" -brief -no_ign_eof </dev/null
}

# Strict listener: same server, CA, identity and protocol; only the group changes.
probe 127.0.0.1:9443 strict.lab.example ./edge-ca.pem X25519MLKEM768
probe 127.0.0.1:9443 strict.lab.example ./edge-ca.pem X25519

# Compatibility listener: both runs should succeed with their offered group.
probe 127.0.0.1:8443 edge.lab.example ./edge-ca.pem X25519MLKEM768
probe 127.0.0.1:8443 edge.lab.example ./edge-ca.pem X25519
```

- **Pass the positive check** only with TLS 1.3, successful chain and hostname verification, and the expected negotiated group in the output (for the hybrid case, `X25519MLKEM768`). Check exit status too; don't infer success from a cipher suite or a TCP connect. Use only a fresh session (no `-sess_in` or `-reconnect`). For mTLS, add the same trusted `-cert`/`-key` on both runs and separately check that missing or untrusted client credentials fail.
- **Pass the strict negative check** only if a known-capable classical-only client gets a TLS handshake rejection (e.g. no shared group/handshake failure), not a DNS, CA, hostname, or TCP failure. The classical success on the compatibility listener is a control. Separately test TLS 1.2 rejection and absent/unrecognized SNI on the strict listener; also keep correct SNI and change only `-verify_hostname` (or use an unrelated test CA) to confirm certificate verification fails with compatible groups. A rejected handshake does not produce a verified peer.
- **Test the real proxy leg:** a direct `probe` to `127.0.0.1:8444` with `origin.lab.example` and the origin CA tests the origin, not NGINX's upstream policy. Send a certificate-verified request through a staging edge configured with the `/api/` proxy location, and use origin-side group/SNI telemetry. With the example edge address, use `curl --noproxy '*' --resolve edge.lab.example:8443:127.0.0.1 --cacert ./edge-ca.pem https://edge.lab.example:8443/api/healthz` (serve that path at the origin). In staging, pair the strict upstream policy with a hybrid-capable origin (success, hybrid observed), then an otherwise identical TLS 1.3 origin restricted to `X25519` (upstream handshake failure). Test a trusted but wrong-SAN origin cert separately; NGINX must fail verification. Use one test origin, no retries to other backends, and fresh upstream connections (no keepalive pool; `proxy_ssl_session_reuse off;` in the canary location). For HTTPX/Boto3, use the actual client/transport on an authorized fixture or staging endpoint rather than treating `s_client` as SDK evidence; Python 3.15 [`SSLSocket.group()`](https://docs.python.org/3.15/library/ssl.html#ssl.SSLSocket.group) can report the negotiated group when you own the socket.

Record the peer/SNI, route, versions, trust and protocol, group, session reuse, and failure reason. Test fresh and resumed behavior separately before making an enforcement claim; invalidate pre-policy sessions at cutover and keep early data disabled unless it has its own reviewed policy. Watch handshake errors and timeouts (hybrid ClientHello sizes can expose middlebox problems); keep a documented rollback to the tested compatibility policy. No production probe is required for this reference; staging observations are not production evidence.
