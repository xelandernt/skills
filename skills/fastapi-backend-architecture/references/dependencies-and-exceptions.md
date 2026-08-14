# Dependencies And Exceptions

Assemble request-scoped objects in one shared dependencies module. Export every provider through an `Annotated` alias so endpoints stay short and stable. Use exceptions to report domain failures without coupling services and repositories to HTTP.

## Why Centralized

One `app/dependencies.py` keeps the wiring graph in a single place instead of scattering `get_<feature>_repository` and `get_<feature>_service` providers across feature modules. Endpoints depend only on aliases such as `ProjectServiceDep`, so provider names can change without touching route signatures, and multi-dependency services compose by listing other aliases instead of repeating `Depends()` chains.

## The Dependencies Module

Keep the shared session provider in the database module. Put request-scoped providers in `app/dependencies.py`.

```python
# database/postgresql.py
from collections.abc import AsyncIterator
from typing import Final

from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine
from sqlalchemy.orm import declarative_base

from my_app.config import CONFIG

Base: Final = declarative_base()
_ENGINE = create_async_engine(CONFIG.postgresql.connection_url)
_SESSION_FACTORY = async_sessionmaker(_ENGINE, expire_on_commit=False, autoflush=True)


async def get_async_session() -> AsyncIterator[AsyncSession]:
    async with _SESSION_FACTORY() as session:
        yield session
```

```python
# app/dependencies.py
from collections.abc import AsyncIterator
from typing import Annotated

from fastapi import Depends
from sqlalchemy.ext.asyncio import AsyncSession

from my_app.app.projects.repository import ProjectRepository
from my_app.app.projects.service import ProjectService
from my_app.database.postgresql import get_async_session


async def get_request_session() -> AsyncIterator[AsyncSession]:
    async for session in get_async_session():
        yield session


AsyncSessionDep = Annotated[AsyncSession, Depends(get_request_session)]


def get_project_repository(session: AsyncSessionDep) -> ProjectRepository:
    """Provide the request-scoped project repository."""
    return ProjectRepository(session)


ProjectRepositoryDep = Annotated[ProjectRepository, Depends(get_project_repository)]


def get_project_service(repository: ProjectRepositoryDep) -> ProjectService:
    """Compose the project service for one request."""
    return ProjectService(repository)


ProjectServiceDep = Annotated[ProjectService, Depends(get_project_service)]
```

Provider rules:

- Keep providers plain `def`. Construction is cheap; reserve `async def` for async resource acquisition.
- Keep providers thin. They construct and compose objects; services enforce rules.
- Pair every provider with `XxxDep = Annotated[Xxx, Depends(get_xxx)]` directly beneath it.
- Name aliases by what they provide: `CurrentUserDep`, `CatalogServiceDep`.
- For process-scoped singletons such as adapters and clients, use `functools.lru_cache` and close them in the app lifespan.

```python
from functools import lru_cache


@lru_cache
def get_email_client() -> EmailClient:
    return EmailClient(
        client_id=CONFIG.email.client_id,
        client_secret=CONFIG.email.client_secret,
    )


EmailClientDep = Annotated[EmailClient, Depends(get_email_client)]
```

For a synchronous SQLAlchemy project, the alias pattern is unchanged: `get_request_session` yields a `Session`, and repository/service providers remain plain `def`.

## Endpoint Injection

Endpoint code depends on service aliases, not on providers, repositories, or sessions.

```python
# app/projects/endpoints.py
from fastapi import APIRouter, HTTPException, status

from my_app.app.dependencies import ProjectServiceDep
from my_app.app.projects.exceptions import ProjectNotFoundException
from my_app.app.projects.schema import ProjectResponse

router = APIRouter(prefix="/projects", tags=["projects"])


@router.get("/{project_id}")
async def get_project(
    project_id: str,
    service: ProjectServiceDep,
) -> ProjectResponse:
    try:
        return await service.get_project(project_id)
    except ProjectNotFoundException as exc:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND, detail=str(exc)
        ) from exc
```

Use an underscore parameter for dependencies whose value the endpoint does not read, such as CSRF or rate-limit guards.

```python
@router.post("/")
async def create_project(
    project: ProjectCreate,
    service: ProjectServiceDep,
    _: CsrfProtectionDep,
) -> ProjectResponse:
    return await service.create_project(project)
```

## Multi-Dependency Service

When a service needs another repository or an external client, add the alias to the service provider. Keep construction out of route functions.

```python
# app/dependencies.py
def get_membership_service(
    memberships: MembershipRepositoryDep,
    email: EmailClientDep,
) -> MembershipService:
    """Compose the membership service for one request."""
    return MembershipService(memberships, email)


MembershipServiceDep = Annotated[MembershipService, Depends(get_membership_service)]
```

```python
# app/membership/endpoints.py
@router.post("/apply")
async def apply_for_membership(
    application_data: MembershipApplicationCreate,
    service: MembershipServiceDep,
) -> MembershipApplicationResponse:
    try:
        application = await service.create_application(application_data)
    except MembershipApplicationAlreadyExistsException as exc:
        raise HTTPException(
            status_code=status.HTTP_409_CONFLICT, detail=str(exc)
        ) from exc
    return MembershipApplicationResponse.model_validate(application)
```

## Auth Dependencies

Authentication and authorization dependencies belong at the HTTP boundary because they interpret request state. Define them in `app/dependencies.py` and export them as aliases like everything else.

```python
# app/dependencies.py
from fastapi import Depends, HTTPException, Request, status

from my_app.app.users.models import User


async def get_current_user(request: Request, service: AuthServiceDep) -> User:
    """Resolve the active user from the session cookie."""
    token = request.cookies.get(CONFIG.auth.session_cookie_name)
    return await service.get_current_user(token)


CurrentUserDep = Annotated[User, Depends(get_current_user)]


async def admin_required(current_user: CurrentUserDep) -> User:
    if not current_user.is_admin:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Only admin users can perform this action",
        )
    return current_user


AdminRequiredDep = Annotated[User, Depends(admin_required)]
```

Use auth dependencies either as parameters when the endpoint needs the user, or as route dependencies when only access control is needed.

```python
@router.post("/", dependencies=[Depends(admin_required)])
async def create_project(
    project: ProjectCreate,
    service: ProjectServiceDep,
) -> ProjectResponse:
    return await service.create_project(project)
```

## Domain Exceptions

Feature exceptions are plain Python exceptions. They live in `exceptions.py`, are raised by services for business failures, and are translated to HTTP by endpoints.

```python
# app/projects/exceptions.py
class ProjectException(Exception):
    """Base exception for project-related errors."""


class ProjectNotFoundException(ProjectException):
    """Raised when a project is not found."""


class ProjectAlreadyExistsException(ProjectException):
    """Raised when a project already exists."""
```

```python
# app/projects/service.py
async def get_project(self, project_id: str) -> ProjectResponse:
    project = await self.project_repository.get_by_id(project_id)
    if not project:
        raise ProjectNotFoundException(f"Project with id '{project_id}' not found")
    return ProjectResponse.model_validate(project)
```

```python
# app/projects/endpoints.py
@router.get("/{project_id}")
async def get_project(
    project_id: str,
    service: ProjectServiceDep,
) -> ProjectResponse:
    try:
        return await service.get_project(project_id)
    except ProjectNotFoundException as exc:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND, detail=str(exc)
        ) from exc
```

## Anti-Patterns

Do not scatter providers across feature modules beside the objects they build. The old per-feature style splits the wiring graph and forces endpoints to import each provider by name.

```python
# app/projects/repository.py
async def get_project_repository(
    session: AsyncSession = Depends(get_async_session),
) -> "ProjectRepository":
    return ProjectRepository(session)
```

Do not call `Depends(get_<...>)` in route signatures. Depend on aliases instead.

```python
@router.get("/{project_id}")
async def get_project(
    project_id: str,
    service: ProjectService = Depends(get_project_service),
) -> ProjectResponse:
    ...
```

Do not construct the dependency chain inside endpoints.

```python
@router.get("/{project_id}")
async def get_project(project_id: str, session: AsyncSessionDep):
    repository = ProjectRepository(session)
    service = ProjectService(repository)
    return await service.get_project(project_id)
```

Do not make providers `async def` when they do no async work.

```python
async def get_project_repository(session: AsyncSessionDep) -> ProjectRepository:
    return ProjectRepository(session)
```

Do not raise `HTTPException` from repositories or services.

```python
class ProjectService:
    async def get_project(self, project_id: str) -> ProjectResponse:
        project = await self.project_repository.get_by_id(project_id)
        if project is None:
            raise HTTPException(status_code=404, detail="Project not found")
        return ProjectResponse.model_validate(project)
```

Do not put domain rules in providers. Providers should construct objects; services enforce rules.

```python
def get_project_repository(session: AsyncSessionDep) -> ProjectRepository:
    if not await project_feature_enabled():
        raise HTTPException(status_code=403)
    return ProjectRepository(session)
```
