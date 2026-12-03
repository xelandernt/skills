# AWS post-quantum migration: CDK and Pulumi TypeScript

Snapshot: **December 3, 2026**. Read the [per-hop AWS support matrix](aws.md) first. Change the construct that owns the actual listener, distribution, API or domain; do not create a duplicate resource to patch an existing one. The examples below show configuration, not a deployment recipe.

## Pinned schema versions

| Package | Version checked | Source |
| --- | --- | --- |
| AWS CDK construct library and CLI | `aws-cdk-lib@2.278.0`, `aws-cdk@2.1149.0`, `constructs@10.8.1` | [Library release](https://github.com/aws/aws-cdk/releases/tag/v2.278.0) · [Listener policy enum](https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_elasticloadbalancingv2.SslPolicy.html) · [CLI package](https://registry.npmjs.org/aws-cdk/2.1149.0) |
| Pulumi AWS (Classic) | `@pulumi/aws@7.55.0` | [Release](https://github.com/pulumi/pulumi-aws/releases/tag/v7.55.0) · [REST API](https://www.pulumi.com/registry/packages/aws/api-docs/apigateway/restapi/) · [Listener](https://www.pulumi.com/registry/packages/aws/api-docs/lb/listener/) |
| Pulumi AWS Native | `@pulumi/aws-native@1.86.0` | [Release](https://github.com/pulumi/pulumi-aws-native/releases/tag/v1.86.0) · [Private domain](https://www.pulumi.com/registry/packages/aws-native/api-docs/apigateway/domainnamev2/) |

Checks use the installed versioned TypeScript declarations, not just the rolling API reference (TypeScript `5.9.3`, Node `22.17.1`, Pulumi core SDK `3.279.0`). Pin the provider plugins as well as npm dependencies in real projects. These are schema versions, not minimum versions or evidence of live service acceptance.

## CDK

| Resource | Checked TypeScript property paths |
| --- | --- |
| ALB HTTPS / NLB TLS | L2 `ApplicationListenerProps.sslPolicy` / `NetworkListenerProps.sslPolicy` (or `addListener` props), e.g. `elbv2.SslPolicy.TLS13_12_RES_PQ`, `FIPS_TLS13_12_RES_PQ`, `TLS13_13_PQ`, `FIPS_TLS13_13_PQ`. Use HTTPS for ALB and TLS for NLB. Both emit `AWS::ElasticLoadBalancingV2::Listener.Properties.SslPolicy`. The ALB 2026 `CNSA2-INTEROP1`/`INTEROP2` strings are **absent from the pinned L2 enum**: use `CfnListener.sslPolicy: string` or set the existing L2's `CfnListener` child as below. `INTEROP3` is backend-only, not an IaC input. There is no independent target SSL policy. [CloudFormation listener](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-elasticloadbalancingv2-listener.html) |
| CloudFront | `DistributionProps.minimumProtocolVersion: cf.SecurityPolicyProtocol.TLS_V1_3_2025` (or `TLS_V1_2_2025`) for a custom viewer certificate; `HttpOrigin` props `protocolPolicy: cf.OriginProtocolPolicy.HTTPS_ONLY`, `originSslProtocols: [cf.OriginSslPolicy.TLS_V1_2]`. L1 `CfnDistribution.distributionConfig.viewerCertificate.minimumProtocolVersion` and `distributionConfig.origins[].customOriginConfig.{originProtocolPolicy,originSslProtocols}`. Use `TLSv1.3_2025`, `https-only`, `['TLSv1.2']` respectively as L1 strings. With the default CloudFront certificate, CloudFront sets the viewer policy to `TLSv1`; don't infer a custom policy from synth, and don't change the policy solely to switch on hybrid. [ViewerCertificate](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-properties-cloudfront-distribution-viewercertificate.html) · [CustomOriginConfig](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-properties-cloudfront-distribution-customoriginconfig.html) |
| REST API default hostname | The pinned `RestApi` L2 has **no** `securityPolicy` or `endpointAccessMode` prop. Set `CfnRestApi.{securityPolicy,endpointAccessMode}` (including on the existing L2's default child) and preserve its `endpointConfiguration.types` (`REGIONAL`/`PRIVATE`) and access policy. Or use `x-amazon-apigateway-security-policy` in OpenAPI and configure endpoint access mode explicitly; avoid conflicting ownership with explicit resource properties. [RestApi](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-apigateway-restapi.html) · [OpenAPI extension](https://docs.aws.amazon.com/apigateway/latest/developerguide/openapi-extensions-security-policy.html) |
| REST custom domain | Regional L2 `DomainName` uses `securityPolicy: apigw.SecurityPolicy.TLS13_1_2_PFS_PQ_2025_09` and `endpointAccessMode: apigw.EndpointAccessMode.BASIC` or `.STRICT`. The L2 enum lacks the FIPS PFS PQ policy: use the exact string on `CfnDomainName` (same lower-camel properties). Private custom domain uses `CfnDomainNameV2.{securityPolicy,endpointAccessMode}`, with `endpointConfiguration.types: ['PRIVATE']` and its separate access association, mapping, resource policies and DNS. Do not patch `apigatewayv2` HTTP/WebSocket constructs for REST. [DomainName](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-apigateway-domainname.html) · [DomainNameV2](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-apigateway-domainnamev2.html) |
| Transfer Family | `CfnServer.securityPolicyName` (SFTP `protocols: ['SFTP']`); `CfnConnector.securityPolicyName` is separate and takes a connector policy, not the server's policy. [Server](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-transfer-server.html) · [Connector](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-transfer-connector.html) |
| KMS and Private CA signing | `kms.Key` props `keySpec: kms.KeySpec.ML_DSA_65`, `keyUsage: kms.KeyUsage.SIGN_VERIFY`; L1 `CfnKey.{keySpec,keyUsage}` takes strings. `acmpca.CfnCertificateAuthority.{keyAlgorithm,signingAlgorithm}` takes strings such as `ML_DSA_65` alongside `type` and `subject`. Creating a CA is not activating it or distributing trust. [KMS key](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-kms-key.html) · [Private CA](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-acmpca-certificateauthority.html) |

The local synthesis fixture below uses a dummy ARN and origin. It checks generated policy properties, not working listener targets, DNS, a certificate or an API deployment. For an existing L2 listener use the `CfnListener` child instead of creating `InteropListener`; use only one applicable policy per listener.

```typescript
import { App, Stack, aws_apigateway as apigw, aws_cloudfront as cf,
  aws_cloudfront_origins as origins, aws_certificatemanager as acm,
  aws_elasticloadbalancingv2 as elbv2, aws_kms as kms,
  aws_acmpca as pca, aws_transfer as transfer } from 'aws-cdk-lib';

const app = new App();
const stack = new Stack(app, 'PqFixture');
const certArn = 'arn:aws:acm:us-east-1:111122223333:certificate/00000000-0000-0000-0000-000000000000';
const cert = acm.Certificate.fromCertificateArn(stack, 'Cert', certArn);
const pqRest = 'SecurityPolicy_TLS13_1_2_PFS_PQ_2025_09';
const compat = elbv2.SslPolicy.TLS13_12_RES_PQ;
const interop = 'ELBSecurityPolicy-TLS13-1-3-CNSA2-INTEROP1-FIPS-PQ-2026-07';

new cf.Distribution(stack, 'Edge', {
  certificate: cert, domainNames: ['www.example.com'],
  minimumProtocolVersion: cf.SecurityPolicyProtocol.TLS_V1_3_2025,
  defaultBehavior: {
    viewerProtocolPolicy: cf.ViewerProtocolPolicy.REDIRECT_TO_HTTPS,
    origin: new origins.HttpOrigin('origin.example.com', {
      protocolPolicy: cf.OriginProtocolPolicy.HTTPS_ONLY,
      originSslProtocols: [cf.OriginSslPolicy.TLS_V1_2],
    }),
  },
});
const loadBalancerArn = (kind: 'app' | 'net') =>
  `arn:aws:elasticloadbalancing:us-east-1:111122223333:loadbalancer/${kind}/example/0123456789abcdef`;
new elbv2.CfnListener(stack, 'InteropListener', {
  loadBalancerArn: loadBalancerArn('app'), port: 443, protocol: 'HTTPS',
  certificates: [{ certificateArn: certArn }], sslPolicy: interop,
  defaultActions: [{ type: 'fixed-response', fixedResponseConfig: { statusCode: '404' } }],
});
new elbv2.CfnListener(stack, 'CompatNlb', {
  loadBalancerArn: loadBalancerArn('net'), port: 443, protocol: 'TLS',
  certificates: [{ certificateArn: certArn }], sslPolicy: compat,
  defaultActions: [{ type: 'forward',
    targetGroupArn: 'arn:aws:elasticloadbalancing:us-east-1:111122223333:targetgroup/example/0123456789abcdef' }],
});
const api = new apigw.RestApi(stack, 'Rest', {
  endpointTypes: [apigw.EndpointType.REGIONAL], deploy: false,
});
api.root.addMethod('GET', new apigw.MockIntegration());
const rest = api.node.defaultChild as apigw.CfnRestApi;
rest.securityPolicy = pqRest;
rest.endpointAccessMode = 'BASIC';
new apigw.DomainName(stack, 'Domain', {
  domainName: 'api.example.com', certificate: cert,
  endpointType: apigw.EndpointType.REGIONAL,
  securityPolicy: apigw.SecurityPolicy.TLS13_1_2_PFS_PQ_2025_09,
  endpointAccessMode: apigw.EndpointAccessMode.BASIC,
});
new apigw.CfnDomainNameV2(stack, 'PrivateDomain', {
  domainName: 'private.example.com', certificateArn: certArn,
  endpointConfiguration: { types: ['PRIVATE'] },
  securityPolicy: pqRest, endpointAccessMode: 'BASIC',
});
new transfer.CfnServer(stack, 'Sftp', {
  protocols: ['SFTP'], securityPolicyName: 'TransferSecurityPolicy-2025-03',
});
new kms.Key(stack, 'Signing', { keySpec: kms.KeySpec.ML_DSA_65, keyUsage: kms.KeyUsage.SIGN_VERIFY });
new pca.CfnCertificateAuthority(stack, 'Ca', {
  type: 'ROOT', keyAlgorithm: 'ML_DSA_65', signingAlgorithm: 'ML_DSA_65',
  subject: { commonName: 'Fixture CA' },
});
app.synth();
```

## Pulumi

Classic property names are not CloudFormation paths. AWS Native is a separate provider; don't swap it into an existing stack without planning imports/state/ownership. These are typed fragments, to be merged into complete resource args, not a Pulumi program to run as-is.

```typescript
import * as aws from '@pulumi/aws';
import * as native from '@pulumi/aws-native';

const pqRest = 'SecurityPolicy_TLS13_1_2_PFS_PQ_2025_09';
const compat = 'ELBSecurityPolicy-TLS13-1-2-Res-PQ-2025-09';
const rest = {
  endpointConfiguration: { types: 'REGIONAL' },
  securityPolicy: pqRest, endpointAccessMode: 'BASIC',
} satisfies Pick<aws.apigateway.RestApiArgs, 'endpointConfiguration' | 'securityPolicy' | 'endpointAccessMode'>;
const regionalDomain = {
  endpointConfiguration: { types: 'REGIONAL' },
  securityPolicy: pqRest, endpointAccessMode: 'BASIC',
} satisfies Pick<aws.apigateway.DomainNameArgs, 'endpointConfiguration' | 'securityPolicy' | 'endpointAccessMode'>;
const classicPrivateDomainTls = {
  securityPolicy: pqRest, endpointAccessMode: 'BASIC',
} satisfies Pick<aws.apigateway.DomainNameArgs, 'securityPolicy' | 'endpointAccessMode'>;

// References to existing resources/values; don't recreate them for a TLS policy edit.
declare const privateDomain: aws.apigateway.DomainName;
declare const privateApi: aws.apigateway.RestApi;
declare const executeApiVpce: aws.ec2.VpcEndpoint;
declare const stage: aws.apigateway.Stage;
const privateDomainAccess = {
  domainNameArn: privateDomain.arn,
  accessAssociationSource: executeApiVpce.id, accessAssociationSourceType: 'VPCE',
} satisfies aws.apigateway.DomainNameAccessAssociationArgs;
const privateBasePath = {
  domainName: privateDomain.domainName, domainNameId: privateDomain.domainNameId,
  restApi: privateApi.id, stageName: stage.stageName,
} satisfies aws.apigateway.BasePathMappingArgs;

const nativePrivateDomain = {
  endpointConfiguration: { types: ['PRIVATE'] },
  securityPolicy: pqRest, endpointAccessMode: 'BASIC',
} satisfies Pick<native.apigateway.DomainNameV2Args, 'endpointConfiguration' | 'securityPolicy' | 'endpointAccessMode'>;
const listener = {
  protocol: 'HTTPS', sslPolicy: compat, // 'TLS' on NLB
} satisfies Pick<aws.lb.ListenerArgs, 'protocol' | 'sslPolicy'>;
const viewer = {
  sslSupportMethod: 'sni-only', minimumProtocolVersion: 'TLSv1.3_2025',
} satisfies aws.types.input.cloudfront.DistributionViewerCertificate;
const origin = {
  httpPort: 80, httpsPort: 443, originProtocolPolicy: 'https-only', originSslProtocols: ['TLSv1.2'],
} satisfies aws.types.input.cloudfront.DistributionOriginCustomOriginConfig;
const server = {
  protocols: ['SFTP'], securityPolicyName: 'TransferSecurityPolicy-2025-03',
} satisfies Pick<aws.transfer.ServerArgs, 'protocols' | 'securityPolicyName'>;
const signingKey = {
  customerMasterKeySpec: 'ML_DSA_65', keyUsage: 'SIGN_VERIFY',
} satisfies aws.kms.KeyArgs;
const ca = {
  type: 'ROOT', certificateAuthorityConfiguration: {
    keyAlgorithm: 'ML_DSA_65', signingAlgorithm: 'ML_DSA_65', subject: { commonName: 'Fixture CA' },
  },
} satisfies aws.acmpca.CertificateAuthorityArgs;
```

- Use `aws.cloudfront.Distribution` with `viewerCertificate: { ...viewer, acmCertificateArn }` (the certificate is in `us-east-1`) and `origins[].customOriginConfig: origin`. AWS Native mirrors CloudFormation under `native.cloudfront.DistributionArgs.distributionConfig`. There is no hybrid boolean for CloudFront viewers, and neither provider can add origin TLS 1.3 by passing an unrecognized string.
- `aws.lb.Listener.sslPolicy` and `native.elasticloadbalancingv2.Listener.sslPolicy` accept the exact AWS policy string; for ALB CNSA interop use the documented `INTEROP1` or `INTEROP2` value, not `INTEROP3`. Configure the target protocol separately; there is no target-group `sslPolicy`.
- Classic REST and custom domain `endpointConfiguration.types` are **single strings** in this pin (unlike L1/Native lists). For a private API use `PRIVATE` and retain its VPC endpoint configuration and resource policy. For a Regional domain use `REGIONAL` and `regionalCertificateArn`. Native `apigateway.RestApi` and `DomainName` also expose `securityPolicy` and `endpointAccessMode`.
- **Classic private custom domain, in place:** In `@pulumi/aws@7.55.0`, use the existing `aws.apigateway.DomainName` with `endpointConfiguration: { types: 'PRIVATE' }` (only `dualstack` is supported if specifying `ipAddressType`), `certificateArn`, and the private domain's `policy`. Merge only `classicPrivateDomainTls` into that resource's args for the policy change. The pinned Classic provider patches the two properties via `UpdateDomainName`, passing the private `DomainNameId`; it does not require `DomainNameV2` or AWS Native. Confirm an update, not replacement, in an approved preview and stop if it would replace the domain or its dependents. Native `apigateway.DomainNameV2` remains an option for an already Native-owned domain, subject to CloudFormation replacement behavior. [Classic domain](https://www.pulumi.com/registry/packages/aws/api-docs/apigateway/domainname/) · [Pinned provider update path](https://github.com/hashicorp/terraform-provider-aws/blob/22e15d8b32e0c8bac1378a058b6d087c0191c1da/internal/service/apigateway/domain_name.go)
- **Keep private invocation wired:** Retain the Classic `aws.apigateway.DomainNameAccessAssociation` between the private domain ARN and the consumer's `execute-api` interface VPC endpoint, and the private `aws.apigateway.BasePathMapping` keyed by **both** domain name and `domainNameId`, pointing to the existing REST API and stage. The fragments above show the wiring if either resource is needed; preserve existing resource identities and base paths on a TLS-only edit. Keep the private DNS, domain and API resource policies, VPC endpoint policy, and default endpoint setting intact. [Access association](https://www.pulumi.com/registry/packages/aws/api-docs/apigateway/domainnameaccessassociation/) · [Base path mapping](https://www.pulumi.com/registry/packages/aws/api-docs/apigateway/basepathmapping/)
- For Transfer Family use `aws.transfer.Server.securityPolicyName` / `aws.transfer.Connector.securityPolicyName` (Native counterparts have the same property). For signing, Native `kms.Key` uses `keySpec`, not Classic `customerMasterKeySpec`; Native `acmpca.CertificateAuthority` has top-level `keyAlgorithm`, `signingAlgorithm`, and `subject`, unlike Classic. API client hybrid TLS for KMS/ACM/Secrets Manager/S3 does not use any of these resource settings.

## VPN schema lag

The [CloudFormation tunnel reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-properties-ec2-vpnconnection-vpntunneloptionsspecification.html) lists `Phase1AdditionalKeyExchanges` and `Phase2AdditionalKeyExchanges`, but the pinned generated CDK L1 `CfnVPNConnection.VpnTunnelOptionsSpecificationProperty` and Native `VpnConnectionVpnTunnelOptionsSpecificationArgs` omit both. CDK L1 and Native expose `vpnTunnelOptionsSpecifications[].ikeVersions: [{ value: 'ikev2' }]`; Classic `aws.ec2.VpnConnection` exposes `tunnel1IkeVersions` and `tunnel2IkeVersions` as string lists, but no additional exchange fields in this pin. Setting only IKEv2 is not PQ. The [EC2 API](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_ModifyVpnTunnelOptionsSpecification.html) supports `Phase1AdditionalKeyExchange.N` and `Phase2AdditionalKeyExchange.N` (each with round, methods and required/optional setting; see [request type](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_VpnAdditionalKeyExchangeRequest.html)). Prefer an updated, tested schema. If evaluating raw overrides, check the actual regional CloudFormation resource schema and validate in a sandbox first; synth accepting an override or the rendered doc listing an array is not evidence that CloudFormation accepts its items. If using the EC2 API out of band, document ownership/drift, plan rollback and stage one tunnel at a time.

## Verification and rollout

**Default to static inspection.** Read source, lockfiles, installed declarations, and existing templates or sanitized diffs without executing the project. Get explicit prior approval before any local execution (including dependency installation, typechecks, synth, or preview) or live environment reads (including state/backend access, cloud describes, logs, or TLS probes). Synth and preview execute project code and can do live lookups; local execution approval does not authorize those reads or deployment. Use only approved, installed, version-pinned tools, runtimes and provider plugins from the project's lockfile or toolchain; no opportunistic `npx` downloads or automatic plugin installs. If a pin is missing, stop and request approval for setup rather than fetching it.

1. **Inspect desired state.** If approved, use the installed pinned TypeScript binary (for example `./node_modules/.bin/tsc --noEmit`), then the installed pinned CDK CLI for `cdk synth` or pinned Pulumi CLI and provider for `pulumi preview --diff`. Scope any approved live reads to the intended account, stack and Region. Inspect the emitted `SslPolicy`, viewer `MinimumProtocolVersion`, custom origin `OriginProtocolPolicy` and `OriginSSLProtocols`, API/domain `SecurityPolicy` and `EndpointAccessMode`, and the other fields above. Check replacements, old listeners/policies, certificate and mTLS settings, default hostname, domain routing and REST stage/deployment changes. CloudFormation marks a private `DomainNameV2.SecurityPolicy` update as **replacement** even though the service exposes policy updates; treat these as different workflows and review the change set for dependent mappings and access associations. Do not assume changing a REST L1 property will produce a new CDK deployment logical ID or a new Pulumi deployment; inspect the stage/deployment diff explicitly. A typecheck sees TypeScript shapes; synth sees a template; preview can expose provider validation or replacement, but none proves AWS accepts the change or the peer negotiates ML-KEM. A CloudFormation change set is not a handshake test either.
2. **After an approved canary deployment, read actual settings if separately approved.** Use `elbv2 describe-listeners` / `describe-ssl-policies`, `cloudfront get-distribution-config`, `apigateway get-rest-api` / `get-domain-name`, and equivalent Transfer or VPN describes. Check account, Region, endpoint type, full DNS/SNI, stage/config propagation, health checks and status. Regional/Private API TLS policy changes can take about 15 minutes; redeploy the REST stage per the AWS rollout guidance and verify ingress and integrations. Exercise representative older clients; preserve mTLS and host verification. Before moving an API or domain to `STRICT`, plan for the documented roughly 15-minute endpoint outage on `STRICT` → `BASIC`: get an approved maintenance window or shift traffic first to a tested, approved alternate route that preserves access controls. Enhanced → legacy rollback must also unset `endpointAccessMode` (AWS's API uses an empty value, `""`). Confirm the tool emits the clear rather than just omitting the input or trying to set a literal empty string that its schema rejects. Recheck effective settings, routing, and the stage after rollback. See the [API Gateway rollback notes](aws.md#api-gateway-choose-the-policy-for-the-receiving-hostname).
3. **Prove the group on the relevant hop.** For an approved direct probe, use a pinned, group-capable build (for example OpenSSL 3.5+ for `X25519MLKEM768`) from the intended client network. Keep the actual hostname/SNI, route, ALPN, CA trust (`-CAfile` for private trust if needed), and client authentication. Use a fresh full handshake: no pooled connection, saved session, PSK resumption, or early data. Confirm the negotiated group, not just TLS 1.3 or handshake success. For pure ALB CNSA interop, use a client that supports `MLKEM1024`. A PQ-only offer verifies capability, not enforcement.
   - **For an enforcement claim, test classical alternatives.** Pair the positive test with otherwise identical classical-only offers. Test each applicable group separately (for example `X25519`, `P-256`, `P-384`, `P-521`, and finite-field DHE where applicable), plus a representative classical-only default offer. Test TLS 1.2 and any other relevant legacy versions separately, even if they should be disabled; include classical key exchanges those versions allow. Use a compatible known-good control to confirm the client can send each offer. Keep trust, client identity, DNS/SNI and routing unchanged; distinguish a policy rejection from a client, trust or network failure. Any successful disallowed handshake blocks an enforcement claim.
   - **Cover resumption, early data and alternate transports.** If supported, exercise resumption with tickets from both approved PQ sessions and pre-cutover classical sessions. Check whether resumption includes fresh approved key establishment or is PSK-only, and whether 0-RTT data is accepted before any fresh exchange. Require those paths to meet the stated policy or verify they are rejected/disabled. Test each reachable transport and fallback separately (for example HTTP/3 over QUIC, HTTPS over TCP and client retry paths); a TCP `s_client` result does not cover QUIC. Record the negotiated version/group, resumption and early-data results, transport and route. Mark any untested path **not verified** rather than claiming enforcement.

   ```sh
   openssl s_client -connect "$host:443" -servername "$host" -verify_hostname "$host" \
     -verify_return_error -tls1_3 -groups X25519MLKEM768 -brief </dev/null
   ```

| Hop | Production evidence to collect |
| --- | --- |
| CloudFront viewer | Add `CloudFront-Viewer-TLS-Details` through an origin request policy (or use AWS's helper for access-log enrichment); record `keyExchange` on an origin request with that policy. It describes **viewer** TLS, not origin TLS. Standard `ssl-protocol` and `ssl-cipher` alone do not prove a group. [Viewer header](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/adding-cloudfront-headers.html) · [Standard log fields](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/standard-logs-reference.html) |
| ALB / NLB | ALB **connection** logs `tls_keyexchange` (join to access logs via `conn_trace_id` where available); NLB TLS listener **access** logs `tls_keyexchange`. These are front-end logs. For LB or CloudFront → target/origin, collect the negotiated group from the receiving TLS stack or a controlled handshake trace; a direct origin test bypasses the managed client. [ALB connection logs](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-connection-logs.html) · [NLB TLS access logs](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/load-balancer-access-logs.html) |
| API Gateway | REST `$context.tlsVersion` and `$context.cipherSuite` confirm protocol/cipher, **not** key exchange. Observe the actual client handshake separately for both default and custom hostnames; do not infer egress. [Access-log variables](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-variables-for-access-logging.html) |
| AWS service APIs | Inspect CloudTrail `tlsDetails.keyExchange` where emitted, along with `clientProvidedHostHeader`, TLS version and identity. Enable the relevant data events for object operations, not just management events. S3 server access logs do not include the group. Missing fields are **not verified**, not classical. [CloudTrail record contents](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html) · [S3 examples](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingEncryptionInTransit.PQ-TLS.html) |
| SFTP / VPN | SFTP client debug and Transfer server KEX logs; VPN customer-gateway IKEv2 telemetry for both phases, rekey and failover on both tunnels. Do not substitute status `UP` for proof of an additional exchange. |

**Snapshot validation (2026-12-03):** The original TypeScript fixtures passed strict, no-emit checks against the pinned packages. The added Classic private-domain fragments were checked by static inspection of the pinned SDK declarations and provider source. `cdk synth PqFixture` passed, with assertions on viewer/origin properties, both listener policies, all three REST/domain policies and access modes, Transfer `SecurityPolicyName`, and ML-DSA KMS/Private CA properties. The Pulumi check was against SDK declarations only; no provider plugin preview/check, AWS deployment, or workload log collection was performed.
