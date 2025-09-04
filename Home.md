## PRUEBA TÉCNICA — Double V Parnets

---

### ENTREGABLES
- Código fuente de tres proyectos:
 1) Auth API (.NET 9, PostgreSQL, JWT)
 2) Debts API (.NET 9, PostgreSQL, Redis Cache, CSV export)
 3) Debts Frontend (Next.js 15 App Router, ES/EN, modo oscuro/claro, estilo neumorfismo CSS puro)
- Colecciones Postman unificadas (Auth y Debts)
- OpenAPI/Swagger habilitado en ambas APIs
- Tests (NUnit) en servicios/controladores de backend
- README + Wiki con Quickstart, configuración y respuestas de arquitectura

---

### RESUMEN
Proyecto demo con arquitectura por capas (Domain, Application, Infrastructure, Api/Frontend) y separación por microservicios: Auth (registro/login/perfil con JWT) y Debts (gestión de deudas, filtros, sumarios, exportación CSV). Frontend en Next.js consume ambas APIs, soporta i18n (ES/EN), tema oscuro/claro, y diseño suave con neumorfismo.

---

### Estructura del proyecto
### Microservicio de autenticación
<img width="600" height="700" alt="screely-1756947195941" src="https://github.com/user-attachments/assets/289999a8-c793-468a-b2ab-52901d3ec7d8" />

### Microservicio de deudas

<img width="600" height="700" alt="screely-1756947186372" src="https://github.com/user-attachments/assets/0a6d4e53-803b-493a-9e28-e0d589b59631" />

### Frontend

<img width="600" height="700" alt="screely-1756947175352" src="https://github.com/user-attachments/assets/b443507a-b1c8-421f-ab5b-8194c0b162a5" />


### Puntos a resaltar
- Clean Architecture (capas y contratos claros)
- Configuración por appsettings (conexiones, JWT, Redis, reglas de validación)
- Autenticación JWT y guardas en Frontend (Zustand + middleware de páginas protegidas)
- Cache con Redis (Debts: listados/summary por usuario)
- Exportación CSV (CSVHelper) y Swagger con ejemplos
- i18n full-stack (Frontend ES/EN; mensajes de error legibles en APIs)
- Neumorfismo CSS (sin Tailwind), dark/light persistente en localStorage
- NUnit para servicios y controladores

---

### STACK TECNOLÓGICO
- Backend: .NET 9, ASP.NET Core, EF Core, PostgreSQL, StackExchange.Redis, Swashbuckle (Swagger), CSVHelper, NUnit
- Frontend: Next.js 15 (App Router), React 18, Zustand, Fetch/axios light, CSS puro (variables + themes), Recharts para gráficas
- Dev: Docker opcional para Postgres/Redis, Postman collections, scripts EF

---

### ARRANQUE RÁPIDO (QUICKSTART)
Requisitos: .NET 9 SDK, Node 20+, PostgreSQL 15+, Redis, PNPM/NPM.

1) Bases de datos:
- Crear DB auth_db y debts_db en PostgreSQL
- Configurar cadenas en appsettings.Development.json (ver sección de configuración)
- Ejecutar migraciones:
 - cd auth && dotnet ef database update --project Auth.Infrastructure --startup-project Auth.Api
 - cd debts && dotnet ef database update --project Debts.Infrastructure --startup-project Debts.Api

2) Levantar APIs:
- dotnet run --project Auth.Api → Swagger en http://localhost:5267/swagger
- dotnet run --project Debts.Api → Swagger en http://localhost:5001/swagger

3) Frontend:
- cd frontend && npm install
- Configurar .env.local:
 - NEXT_PUBLIC_AUTH_API=http://localhost:5267
 - NEXT_PUBLIC_DEBTS_API=http://localhost:5001
- npm run dev → http://localhost:3000

4) Probar con Postman:
- Importar la colección unificada (Auth + Debts) y setear {{baseUrlAuth}} y {{baseUrlDebts}}

---

### CONFIGURACIÓN (APPSETTINGS)
**Auth.Api/appsettings.Development.json (ejemplo)**
```json
{
 "ConnectionStrings": {
 "Default": "Host=localhost;Port=5432;Database=auth_db;Username=postgres;Password=postgres"
 },
 "Jwt": {
 "Issuer": "doublev.auth",
 "Audience": "doublev.clients",
 "Secret": "<clave-secreta-larga-para-HS256>",
 "AccessMinutes": 60,
 "RefreshDays": 7
 }
}
```

**Debts.Api/appsettings.Development.json (ejemplo)**
```json
{
 \"ConnectionStrings\": {
 \"Default\": \"Host=localhost;Port=5432;Database=debts_db;Username=postgres;Password=postgres\",
 \"Redis\": \"localhost:6379\"
 },
 \"Jwt\": {
 \"Issuer\": \"doublev.auth\",
 \"Audience\": \"doublev.clients\",
 \"Secret\": \"<misma-clave-Auth-o-clave-conocida>\"
 },
 \"Csv\": {
 \"Delimiter\": \",\",
 \"QuoteAll\": true
 },
 \"ValidationRules\": {
 \"TitleMinLength\": 3,
 \"TitleMaxLength\": 120,
 \"AmountMin\": 0.01
 }
}
```

Frontend/.env.local
```bash
NEXT_PUBLIC_AUTH_API=http://localhost:5267
NEXT_PUBLIC_DEBTS_API=http://localhost:5001
```

---

### SCRIPT INICIAL BASE DE DATOS SQL SERVER (opcional) y PostgreSQL (usado)
PostgreSQL — Auth
sql
CREATE TABLE IF NOT EXISTS users (
 user_id UUID PRIMARY KEY,
 email TEXT NOT NULL UNIQUE,
 password_hash TEXT NOT NULL,
 full_name TEXT NOT NULL,
 role TEXT NOT NULL DEFAULT 'user',
 created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
 updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS refresh_tokens (
 refresh_token_id BIGSERIAL PRIMARY KEY,
 user_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
 token_hash TEXT NOT NULL,
 expires_at TIMESTAMPTZ NOT NULL,
 created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
 revoked_at TIMESTAMPTZ NULL
);


PostgreSQL — Debts
sql
CREATE TYPE debt_status AS ENUM ('Pending','Paid');

CREATE TABLE IF NOT EXISTS debts (
 debt_id BIGSERIAL PRIMARY KEY,
 user_id UUID NOT NULL,
 title TEXT NOT NULL,
 description TEXT NULL,
 amount NUMERIC(12,2) NOT NULL,
 due_date TIMESTAMPTZ NOT NULL,
 status debt_status NOT NULL DEFAULT 'Pending',
 created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
 updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_debts_user ON debts(user_id);


SQL Server (referencia, si se desea portar)
sql
CREATE TABLE [dbo].[Users](
 [UserId] UNIQUEIDENTIFIER PRIMARY KEY,
 [Email] NVARCHAR(256) UNIQUE NOT NULL,
 [PasswordHash] NVARCHAR(MAX) NOT NULL,
 [FullName] NVARCHAR(200) NOT NULL,
 [Role] NVARCHAR(50) NOT NULL DEFAULT 'user',
 [CreatedAt] DATETIME2 NOT NULL DEFAULT SYSUTCDATETIME(),
 [UpdatedAt] DATETIME2 NOT NULL DEFAULT SYSUTCDATETIME()
);

CREATE TABLE [dbo].[Debts](
 [DebtId] BIGINT IDENTITY(1,1) PRIMARY KEY,
 [UserId] UNIQUEIDENTIFIER NOT NULL,
 [Title] NVARCHAR(120) NOT NULL,
 [Description] NVARCHAR(MAX) NULL,
 [Amount] DECIMAL(12,2) NOT NULL,
 [DueDate] DATETIME2 NOT NULL,
 [Status] INT NOT NULL DEFAULT 0, -- 0 Pending, 1 Paid
 [CreatedAt] DATETIME2 NOT NULL DEFAULT SYSUTCDATETIME(),
 [UpdatedAt] DATETIME2 NOT NULL DEFAULT SYSUTCDATETIME()
);


---

### API REFERENCE (SWAGGER)
Auth API
- POST /api/Auth/register → Crea usuario + emite tokens
- POST /api/Auth/login → Autentica + emite tokens
- GET /api/Auth/me → Perfil del usuario (JWT)

Debts API
- GET /api/Debts/user/{userId}?status=(0|1) → Lista deudas por usuario
- GET /api/Debts/{id} → Detalle
- POST /api/Debts → Crear deuda
- PUT /api/Debts/{id} → Actualizar
- DELETE /api/Debts/{id} → Eliminar
- POST /api/Debts/{id}/pay → Marcar pagada (monto a 0, status=Paid)
- GET /api/Debts/summary/{userId} → Totales (paid/pending)
- GET /api/Debts/export/{userId}?format=csv|json&status= → Exportación

Swagger activo:
- Auth: http://localhost:5267/swagger
- Debts: http://localhost:5001/swagger

---

### Respuestas exitosas
Auth → /login (200)
json
{
 \"accessToken\": \"<jwt>\",
 \"expiresAt\": \"2025-09-03T13:42:47Z\",
 \"refreshToken\": \"<token>\",
 \"refreshExpiresAt\": \"2025-09-10T13:12:47Z\",
 \"user\": { \"userId\": \"...\", \"email\":\"user@example.com\", \"fullName\":\"User\", \"role\":\"user\" }
}


Debts → /Debts (201)
json
{ \"id\": 123 }


Debts → /Debts/summary/{userId} (200)
json
{ \"userId\":\"...\", \"totalPaid\":1200.00, \"pendingBalance\":800.00 }


Debts → /Debts/export/{userId}?format=csv (200 text/csv)

Id,UserId,Title,Description,Amount,DueDate,Status
123,7e61...,Credit Card,May statement,0.00,2025-10-01T00:00:00Z,Paid


---

### Modelo de validación (configurable)
Reglas (ejemplo en Debts.Api:ValidationRules):
- TitleMinLength: mínimo de caracteres del título (p.ej. 3)
- TitleMaxLength: máximo del título (p.ej. 120)
- AmountMin: monto mínimo (> 0)
Mensajes legibles en 400 con lista errors[].

#### ValidationOptions (vía appsettings):
json
{
 \"ValidationRules\": {
 \"TitleMinLength\": 3,
 \"TitleMaxLength\": 120,
 \"AmountMin\": 0.01
 }
}


#### Códigos de error típicos (localizados)
- TitleRequired, TitleTooShort, AmountTooLow, DueDateRequired
- NotFound (404), Forbidden (403) si el sub no coincide con userId

---

### Internacionalización (i18n)
- Frontend: i18n en cliente (ES/EN) con estado persistente en cookie lang; cadenas para etiquetas, placeholders y mensajes de UI.
- Backend: mensajes estandarizados en inglés, compatibles con UI multilenguaje.

---

### Manejo de errores
- APIs: respuestas con ErrorResponse { errors: string[] } o MessageResponse { message } y códigos 400/401/403/404.
- Frontend: captura de fallos en llamadas (try/catch) y mensajes de error amigables.

---

### Documentación OpenAPI (Swagger)
- Swashbuckle con EnableAnnotations, ejemplos per-endpoint, seguridad Bearer.
- Endpoints .../swagger/v1/swagger.json listos para importar en herramientas o gateways.

---

### Postman Collection
Colección unificada con carpetas Auth y Debts, variables:
- {{baseUrlAuth}} → http://localhost:5267
- {{baseUrlDebts}} → http://localhost:5001
- {{accessToken}}, {{userId}}
Incluye tests para guardar accessToken tras login.

---

### Tests (NUnit)
- Unit tests a servicios de dominio y controladores (mocks de repositorios)
- Ejecutar: dotnet test en raíz
- Cobertura base en: creación/actualización/pago de deudas; registro/login/me en Auth

---

### Cambiar proveedor de datos
- Debts/Auth: EF Core con PostgreSQL. Para desarrollo rápido se puede usar UseInMemoryDatabase en Infrastructure.DI (sólo pruebas locales). Redis opcional deshabilitable por configuración.

---

## Apéndice — Decisiones de Arquitectura (resumen)
Microservicios: separar Auth y Debts. Comunicación vía JWT (stateless). Posible mensajería (eventos de usuario creado/actualizado) si creciera.

Optimización en la nube (AWS):
- Autenticación: Cognito o Auth API en ECS/Fargate + Secrets Manager
- Base de datos: RDS for PostgreSQL (Multi-AZ)
- Cache/escalado: ElastiCache (Redis) + ECS/Fargate con auto-scaling por CPU
- Balanceo: ALB delante de servicios; CloudFront para Frontend static + SSR en Amplify o ECS

Buenas prácticas de seguridad (3 ejemplos):
- Backend: validar inputs, usar JWT de corta duración + refresh, HTTPS estricto, Secrets en AWS Secrets Manager
- Frontend: no almacenar refresh en localStorage; usar Authorization: Bearer y sanitizar HTML; CSP
- Infra: mínimo privilegio IAM, WAF/Shield, rotación de claves y backup cifrado

PostgreSQL vs NoSQL:
- PostgreSQL: transacciones y relaciones (Auth, Debts, reportes)
- NoSQL: catálogos muy flexibles o eventos de auditoría (alta escritura) → DynamoDB/Mongo

CI/CD:
- Pipeline GitHub Actions: build & test (NUnit/Frontend), análisis estático (Sonar), generar Docker images, push a ECR, desplegar a ECS (o AKS/GKE), migrations gating, smoke tests.
