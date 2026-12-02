# DocuFlow

Proyecto de portafolio: una app web donde se sube un documento (factura, cédula, certificado laboral o RUT), un flujo de n8n con IA lo clasifica, extrae sus datos clave y valida si está completo, y el resultado se ve en una bandeja con estado, datos extraídos e historial.

Regla de oro: nada de código, datos ni documentos de clientes anteriores. Todo es nuevo, con documentos de ejemplo inventados.

## Cómo trabajamos

Somos un equipo de dos y nos necesitamos. Esto es para que Santiago aprenda y pueda defender cada línea en una entrevista, no para que Claude lo haga todo.

1. **Santiago piensa primero.** Antes de cada tarea, preguntarle cómo la resolvería. Escucharlo, cuestionar su idea si hay un problema y darle pistas, pero no la solución completa de entrada.
2. **Santiago escribe el código importante:** entidades y reglas del dominio, casos de uso, endpoints, el flujo de n8n y los componentes del frontend.
3. **Claude puede escribir lo repetitivo o de configuración, avisando antes:** docker-compose, archivos `.csproj`, el YAML de CI, configuración de Tailwind y migraciones.
4. **Pruebas:** alternamos. A veces Santiago escribe la prueba que falla y Claude propone cómo pasarla, a veces al revés.
5. **Revisión como un senior** cuando Santiago escriba código: qué está bien, qué cambiaría y por qué. No reescribirlo; decir qué mejorar y que lo haga él.
6. **Si se atasca más de un rato,** dar una pista más concreta. Solo si lo pide, mostrar la solución, y después pedirle que la explique con sus palabras.
7. **Decisiones de diseño sin patrón claro:** dar las opciones con una recomendación y decidir juntos, agrupadas en un solo mensaje y antes de construir (skill `confirmar-decisiones-diseno`).
8. **Por fases.** No avanzar a la siguiente sin que Santiago lo confirme.
9. **Al cerrar cada fase,** hacerle 2 o 3 preguntas de entrevista sobre lo que se hizo, y darle un resumen de 3 líneas para contarlo en una entrevista.
10. **Commits pequeños.** Los mensajes los escribe Santiago y Claude los corrige si hace falta. Claude no hace commit ni push por su cuenta.

### TDD

Cuando se implemente una funcionalidad o se corrija un bug, seguir rojo → verde → refactor (skill `tdd-rojo-verde`):

1. Escribir primero la prueba y verla fallar **por la razón correcta** (no por un error de compilación ni de configuración, sino porque el comportamiento aún no existe).
2. Escribir el código mínimo para que pase (verde).
3. Refactorizar con las pruebas en verde.

Otras skills útiles más adelante: `mentor-dev` (mentoría y modo examen) y `documento-diseno-tecnico` (documentar un flujo ya construido).

## Convenciones

- Código, nombres, comentarios y commits en **inglés**. README en inglés con un resumen en español.
- Commits pequeños y enfocados, uno por cambio lógico.
- Los secretos nunca van al repo: `.env` está ignorado, y `.env.example` documenta las variables.

## Stack

- **Backend:** ASP.NET Core Web API (.NET 10) con Clean Architecture, EF Core, FluentValidation y Swagger.
- **Base de datos:** PostgreSQL 17.
- **Frontend:** Next.js (App Router) + TypeScript + Tailwind.
- **Automatización:** n8n con un modelo de IA con visión (OCR y clasificación en un solo paso), detrás de una interfaz `IDocumentAnalyzer`. El proveedor de IA aún no está decidido.
- **Pruebas y CI:** xUnit, Testcontainers y GitHub Actions.

La API es el centro: guarda el archivo, le pasa el trabajo a n8n por webhook y recibe el resultado por callback. La API nunca llama a la IA directamente; todo pasa por n8n. El callback `POST /api/documents/{id}/result` va protegido con un secreto compartido en un header y debe ser idempotente.

## Estructura

```
docuflow/
├── backend/
│   ├── DocuFlow.slnx
│   ├── src/
│   │   ├── DocuFlow.Domain/          entidades, estados, reglas
│   │   ├── DocuFlow.Application/     casos de uso, interfaces, DTOs
│   │   ├── DocuFlow.Infrastructure/  EF Core + PostgreSQL, almacenamiento, cliente de n8n
│   │   └── DocuFlow.Api/             endpoints, validación, Swagger
│   └── tests/
│       ├── DocuFlow.UnitTests/
│       └── DocuFlow.IntegrationTests/
├── frontend/                         Next.js + TypeScript + Tailwind
├── n8n/                              flujo exportado en JSON
├── samples/                          documentos de ejemplo inventados
├── docs/                             capturas, GIF y diagrama
└── docker-compose.yml                PostgreSQL + n8n
```

Dependencias entre proyectos: `Application` → `Domain`; `Infrastructure` → `Application`; `Api` → `Application` + `Infrastructure`. El dominio no depende de nada.

## Comandos

Desde la raíz del repo:

```powershell
docker compose up -d                          # PostgreSQL (5432) y n8n (5678)
dotnet build backend/DocuFlow.slnx
dotnet test backend/DocuFlow.slnx
cd frontend; npm run dev                      # Next.js en el puerto 3000
```

## Modelo de datos y API (MVP)

Tablas: `Documents` (con `ExtractedData` y `ValidationErrors` en JSONB), `DocumentEvents` (historial) y `DocumentTypeRules` (reglas editables sin tocar código).

Estados: Pendiente → Procesando → Clasificado / Requiere revisión / Rechazado.

Endpoints: `POST /api/documents`, `GET /api/documents`, `GET /api/documents/{id}`, `POST /api/documents/{id}/result`, `PATCH /api/documents/{id}/review`, `GET /api/health`.

El alcance completo del MVP, las pantallas y el flujo de n8n están en el plan del proyecto (`DocuFlow — Clasificador de documentos con IA (plan de proyecto).md`, en la carpeta Documentos de Santiago).

## Fases

- [x] **Fase 0 — Base:** repo, `docker-compose.yml`, solución .NET con 4 + 2 proyectos, Next.js con Tailwind, este `CLAUDE.md`, GitHub Actions (`.github/workflows/ci.yml`: build + test del backend, lint + build del frontend).
- [ ] **Fase 1 — Backend:** dominio con pruebas unitarias, EF Core + migraciones, `POST` y `GET`, pruebas de integración con Testcontainers.
- [ ] **Fase 2 — Automatización:** flujo n8n, callback con secreto e idempotencia, 8 a 10 documentos de ejemplo, exportar a `n8n/`.
- [ ] **Fase 3 — Frontend:** Subir, Bandeja con filtros, Detalle con historial y revisión.
- [ ] **Fase 4 — Publicar:** despliegue en planes gratuitos, README con GIF, perfil de GitHub.
- [ ] **Fase 5 — Extras:** login con OTP, estado en tiempo real con SignalR, dashboard, modo demo sin n8n.

No avanzar a la siguiente fase sin que Santiago la confirme.
