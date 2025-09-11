## PRUEBA TÉCNICA — Double V Parnets

---

### ENTREGABLES
Repositorios
1) Wiki del proyecto (documentación técnica y funcional)
URL: [https://github.com/leobr95/DebtsDocumental/wiki#postman-collection](https://github.com/leobr95/DebtsDocumental/wiki?utm_source=chatgpt.com#postman-collection)
Qué contiene:
Visión general de la solución (arquitectura, decisiones técnicas, trade-offs).
Guías de despliegue local y configuración.
Referencia de endpoints (Auth y Debts) con ejemplos.
Internacionalización (ES/EN), validaciones y manejo de errores.
Postman Collection lista para importar (enlace directo dentro de la wiki).
Notas de pruebas (unitarias) y cobertura.
Consideraciones de escalabilidad y paso a microservicios.
2) Repositorio documental (README y requisitos)
URL: [https://github.com/leobr95/DebtsDocumental](https://github.com/leobr95/DebtsDocumental?utm_source=chatgpt.com)
Qué contiene:
README con requisitos previos y Quickstart para levantar el entorno.
Variables de entorno y configuraciones mínimas por servicio.
Estructura de carpetas y convenciones de código.
Scripts/consultas auxiliares y enlaces a la Wiki.
3) Microservicio de Autenticación (Auth API)
URL: [https://github.com/leobr95/AuthApi](https://github.com/leobr95/AuthApi?utm_source=chatgpt.com)
Qué contiene:
API .NET con JWT (registro, login, perfil /me).
Persistencia en PostgreSQL (usuarios y refresh tokens – si corresponde).
EF Core Migrations, Swagger/OpenAPI y DTOs tipados.
Validaciones, respuestas estandarizadas y ejemplos en Swagger.
Tests unitarios de capa de aplicación/controlador (cuando aplica).
Endpoints clave:
POST /api/Auth/register
POST /api/Auth/login
GET /api/Auth/me (autenticado)
Variables mínimas (ejemplo): Jwt:Secret, Jwt:Issuer, Jwt:Audience, ConnectionStrings:Default
4) Microservicio de Deudas (Debts API)
URL: [https://github.com/leobr95/DebtsApi](https://github.com/leobr95/DebtsApi?utm_source=chatgpt.com)
Qué contiene:
API .NET para CRUD de deudas, pago de deuda, exportación CSV/JSON y agregaciones.
Persistencia en PostgreSQL y caché en Redis (opcional/configurable).
EF Core Migrations, Swagger/OpenAPI, CSV Helper.
Validaciones configurables, respuestas homogéneas y ejemplos.
Tests unitarios de servicios/controladores (cuando aplica).
Endpoints clave:
GET /api/Debts/user/{userId}?status=…
GET /api/Debts/{id}
POST /api/Debts
PUT /api/Debts/{id}
DELETE /api/Debts/{id}
POST /api/Debts/{id}/pay
GET /api/Debts/summary/{userId}
GET /api/Debts/export/{userId}?format=csv|json
Variables mínimas (ejemplo): ConnectionStrings:Default, Redis (si se habilita cache), y configuración de CORS.
5) Frontend (Next.js / React)
URL: [https://github.com/leobr95/debtsweb](https://github.com/leobr95/debtsweb?utm_source=chatgpt.com)
Qué contiene:
Pantallas: Login/Registro, listado con filtros/ordenamiento, formulario de creación, detalle y pago de deuda.
Consumo de APIs de Auth y Debts con manejo de token (Bearer).
Internacionalización ES/EN, cambio de tema (claro/oscuro), estilo neumorfismo suave (CSS puro).
Componentes reutilizables, estado con zustand, guard de rutas y ejemplos de UI.
Variables mínimas (.env.local):
NEXT_PUBLIC_AUTH_BASE_URL=http://localhost:5267
NEXT_PUBLIC_DEBTS_BASE_URL=http://localhost:5001
Probar con Postman
Importar la colección desde la Wiki: [https://github.com/leobr95/DebtsDocumental/wiki#postman-collection](https://github.com/leobr95/DebtsDocumental/wiki?utm_source=chatgpt.com#postman-collection)
Variables por defecto: baseUrl de cada API, userEmail, userPassword.
Flujo:
Auth / login → copia accessToken.
Debts / ... con header Authorization: Bearer {{accessToken}}.
Usuario de prueba sugerido (si desean validar rápido):
email:    br.david@outloo.com
password: 123469
nombre:   Leonardo Burbano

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

<img width="1601" height="1343" alt="Captura de pantalla 2025-09-03 a la(s) 9 42 50 p m" src="https://github.com/user-attachments/assets/a6d55e75-503f-46a9-851c-1b5ee41d7755" />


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


**Frontend/.env.local**
```bash
NEXT_PUBLIC_AUTH_API=http://localhost:5267
NEXT_PUBLIC_DEBTS_API=http://localhost:5001
```

---

### SCRIPT INICIAL BASE DE DATOS SQL SERVER (opcional) y PostgreSQL (usado)
PostgreSQL — Auth
```sql
CREATE TABLE IF NOT EXISTS users (
 user_id UUID PRIMARY KEY,
 email TEXT NOT NULL UNIQUE,
 password_hash TEXT NOT NULL,
 full_name TEXT NOT NULL,
 role TEXT NOT NULL DEFAULT 'user',
 created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
 updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```


### API REFERENCE (SWAGGER)
Auth API
- POST /api/Auth/register → Crea usuario + emite tokens
- POST /api/Auth/login → Autentica + emite tokens
- GET /api/Auth/me → Perfil del usuario (JWT)

<img width="1523" height="1427" alt="Captura de pantalla 2025-09-03 a la(s) 8 32 30 p m" src="https://github.com/user-attachments/assets/5a45ce6a-557d-41c9-860a-e769bfd9ab4c" />
<img width="1523" height="557" alt="Captura de pantalla 2025-09-03 a la(s) 8 31 08 p m" src="https://github.com/user-attachments/assets/b2815314-2573-4983-8e7c-fc823aadd61f" />
<img width="1523" height="1020" alt="Captura de pantalla 2025-09-03 a la(s) 8 30 49 p m" src="https://github.com/user-attachments/assets/71e0b6de-8337-4396-9169-5fef788d33d2" />


**Debts API**
- GET /api/Debts/user/{userId}?status=(0|1) → Lista deudas por usuario
- GET /api/Debts/{id} → Detalle
- POST /api/Debts → Crear deuda
- PUT /api/Debts/{id} → Actualizar
- DELETE /api/Debts/{id} → Eliminar
- POST /api/Debts/{id}/pay → Marcar pagada (monto a 0, status=Paid)
- GET /api/Debts/summary/{userId} → Totales (paid/pending)
- GET /api/Debts/export/{userId}?format=csv|json&status= → Exportación

<img width="1523" height="1072" alt="Captura de pantalla 2025-09-03 a la(s) 8 51 45 p m" src="https://github.com/user-attachments/assets/5524f8d8-df71-496f-9e61-54e2a461bb72" />
<img width="1523" height="887" alt="Captura de pantalla 2025-09-03 a la(s) 8 51 22 p m" src="https://github.com/user-attachments/assets/8cacbdb1-8e51-4285-9a0b-0bd302ad3cec" />
<img width="1523" height="1092" alt="Captura de pantalla 2025-09-03 a la(s) 8 51 06 p m" src="https://github.com/user-attachments/assets/e8b3c346-7fcc-4049-b007-b973124defcb" />
<img width="1523" height="1052" alt="Captura de pantalla 2025-09-03 a la(s) 8 50 43 p m" src="https://github.com/user-attachments/assets/82c43204-c687-43f2-a0e1-637c859c98dc" />
<img width="1523" height="882" alt="Captura de pantalla 2025-09-03 a la(s) 8 50 27 p m" src="https://github.com/user-attachments/assets/0ce0dc65-82a6-45aa-b768-198a9693acd3" />
<img width="1523" height="1357" alt="Captura de pantalla 2025-09-03 a la(s) 8 50 10 p m" src="https://github.com/user-attachments/assets/49786f6d-63b5-46d1-bbb5-44b2d4f73e39" />
<img width="1523" height="1157" alt="Captura de pantalla 2025-09-03 a la(s) 8 49 42 p m" src="https://github.com/user-attachments/assets/0fc0e445-afce-48f4-b578-8630f7bf8d17" />
<img width="1523" height="1295" alt="Captura de pantalla 2025-09-03 a la(s) 8 49 22 p m" src="https://github.com/user-attachments/assets/1f99d52f-70fd-4d30-b219-6ae29cabd85b" />


**Swagger activo:**
- Auth: http://localhost:5267/swagger
- Debts: http://localhost:5001/swagger

---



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

[Auth + Debts APIs (Local).postman_collection.json](https://github.com/user-attachments/files/22129598/Auth.%2B.Debts.APIs.Local.postman_collection.json)

---

### Tests (NUnit)
- Unit tests a servicios de dominio y controladores (mocks de repositorios)
- Ejecutar: dotnet test en raíz
- Cobertura base en: creación/actualización/pago de deudas; registro/login/me en Auth

---

### Cambiar proveedor de datos
- Debts/Auth: EF Core con PostgreSQL. Para desarrollo rápido se puede usar UseInMemoryDatabase en Infrastructure.DI (sólo pruebas locales). Redis opcional deshabilitable por configuración.

### Frontend

El frontend desarrollado genera valor adicional a lo solicita en la prueba debido a una capa de temas personalizadles por medio de toggles para el ajuste de diseño y otro para el manejo de multiusos idioma separando la capa de idioma en recursos a continuación se muestra funcionamiento del Front 

<img width="1200" height="1343" alt="Captura de pantalla 2025-09-03 a la(s) 9 32 04 p m" src="https://github.com/user-attachments/assets/fd7a0961-95f8-4949-87be-d462a0bb0f5b" />
<img width="1200" height="1343" alt="Captura de pantalla 2025-09-03 a la(s) 9 31 40 p m" src="https://github.com/user-attachments/assets/7f3bdf81-18bf-43cc-a649-151631bcc04a" />
<img width="1200" height="1343" alt="Captura de pantalla 2025-09-03 a la(s) 9 31 29 p m" src="https://github.com/user-attachments/assets/89c11f07-82ce-4808-b7bb-5d31ad1b9c40" />
<img width="1200" height="1343" alt="Captura de pantalla 2025-09-03 a la(s) 9 31 16 p m" src="https://github.com/user-attachments/assets/623ac0a1-8f06-4841-8107-ec0b1296781f" />
<img width="1200" height="1343" alt="Captura de pantalla 2025-09-03 a la(s) 9 31 08 p m" src="https://github.com/user-attachments/assets/90dbec18-4f9b-4d29-84d5-83dd81abe241" />
<img width="1200" height="1343" alt="Captura de pantalla 2025-09-03 a la(s) 9 30 56 p m" src="https://github.com/user-attachments/assets/7a1c39da-0302-4199-b6cf-d66abfe4efac" />
<img width="1200" height="1343" alt="Captura de pantalla 2025-09-03 a la(s) 9 30 34 p m" src="https://github.com/user-attachments/assets/1a33a4fc-0dbf-47a1-bd87-89f956f8f990" />
<img width="1200" height="1343" alt="Captura de pantalla 2025-09-03 a la(s) 9 30 18 p m" src="https://github.com/user-attachments/assets/e8c5313a-edce-4a37-b050-78bb157aab2a" />
<img width="1200" height="1343" alt="Captura de pantalla 2025-09-03 a la(s) 9 30 07 p m" src="https://github.com/user-attachments/assets/d4bbd504-f2e7-4bef-a5bd-adc22f672947" />
<img width="1200" height="1343" alt="Captura de pantalla 2025-09-03 a la(s) 9 29 59 p m" src="https://github.com/user-attachments/assets/366192d7-bbaa-46ec-835b-3fb0ec6fb2fa" />
<img width="1200" height="1343" alt="Captura de pantalla 2025-09-03 a la(s) 9 29 42 p m" src="https://github.com/user-attachments/assets/e328a6fb-8b75-49ec-9461-54a2eade2827" />
<img width="1200" height="1343" alt="Captura de pantalla 2025-09-03 a la(s) 9 29 36 p m" src="https://github.com/user-attachments/assets/73211fbf-fea6-4b78-a363-16210c1408c3" />
<img width="1200" height="1343" alt="Captura de pantalla 2025-09-03 a la(s) 9 29 25 p m" src="https://github.com/user-attachments/assets/904d85e5-7006-4980-8433-8604f12653c9" />
<img width="1200" height="1343" alt="Captura de pantalla 2025-09-03 a la(s) 9 29 16 p m" src="https://github.com/user-attachments/assets/f4f58856-27c8-43c3-86e2-f26f5cd4b1b0" />
<img width="1200" height="1343" alt="Captura de pantalla 2025-09-03 a la(s) 9 29 00 p m" src="https://github.com/user-attachments/assets/ffedcef5-62ce-4877-a1c7-0c5c5a52d112" />
<img width="1200" height="1343" alt="Captura de pantalla 2025-09-03 a la(s) 9 28 44 p m" src="https://github.com/user-attachments/assets/2e5ff387-f168-40f5-882e-7eb94081e18d" />
<img width="1200" height="1343" alt="Captura de pantalla 2025-09-03 a la(s) 9 28 35 p m" src="https://github.com/user-attachments/assets/6e15cb57-868c-41b8-b7b0-a6347ac942b1" />
<img width="1200" height="1343" alt="Captura de pantalla 2025-09-03 a la(s) 9 27 58 p m" src="https://github.com/user-attachments/assets/75cae873-18c4-4512-bf20-513c3ed0d857" />
<img width="1200" height="1343" alt="Captura de pantalla 2025-09-03 a la(s) 9 27 47 p m" src="https://github.com/user-attachments/assets/3b3fbf46-eb87-4bea-8ba7-e1b565b81fcb" />


---
## Fase 2

##  Decisiones de Arquitectura (resumen)
Microservicios: separar Auth y Debts. Comunicación vía JWT (stateless). Posible mensajería (eventos de usuario creado/actualizado) si creciera.

Optimización en la nube (AWS):
- Autenticación: Cognito o Auth API en ECS/Fargate + Secrets Manager
- Base de datos: RDS for PostgreSQL (Multi-AZ)
- Cache/escalado: ElastiCache (Redis) + ECS/Fargate con auto-scaling por CPU
- Balanceo: ALB delante de servicios; CloudFront para Frontend static + SSR en Amplify o ECS

Buenas prácticas de seguridad (3 ejemplos):
- Backend: validar inputs, usar JWT de corta duración, HTTPS estricto, Secrets en AWS Secrets Manager
- Frontend: no almacenar refresh en localStorage; usar Authorization: Bearer y sanitizar HTML
- Separar la capa de seguridad, usando .env para seguridad tener la capa de datos en una capa de seguridad mas robusta, o con servicios de nube como keyvault de azure para manejo de secretos
PostgreSQL vs NoSQL:
- PostgreSQL: transacciones y relaciones (Auth, Debts, reportes)
- NoSQL: catálogos muy flexibles o eventos de auditoría (alta escritura) → DynamoDB/Mongo

CI/CD:
- Pipeline GitHub Actions: build & test (NUnit/Frontend), análisis estático (Sonar), generar Docker images, push a ECR, desplegar a ECS (o AKS/GKE), migrations gating, smoke tests.
