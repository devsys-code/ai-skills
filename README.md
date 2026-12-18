# DevSys Code · AI Skills

Colección de **9 skills personalizadas** de ingeniería asistida por IA creadas por **Daniel Alvarado ([DevSys Code](https://devsys-code.github.io/))** para construir y mantener aplicaciones SaaS multi-tenant con paridad funcional entre múltiples stacks (**Django, FastAPI, NestJS, Angular, React y Vue**).

Estas skills nacieron y se validaron en producción sobre el monorepo [`devsys-code/saas-starter`](https://github.com/devsys-code/saas-starter).

## Catálogo de skills (9)

| Skill | Stack | Propósito | Carpeta |
| --- | --- | --- | --- |
| `django-crud` | Django 6 / DRF | Genera o amplía un CRUD completo (modelo, migración, serializer, filtro, vistas, URLs, registro, tests y contrato frontend) siguiendo el patrón `mod/tsk/tsk`. | [`skills/django-crud`](skills/django-crud) |
| `fastapi-crud` | FastAPI / SQLAlchemy | Genera o amplía un CRUD completo (modelo SQLAlchemy, migración Alembic, DTOs Pydantic, filtro, servicio, router, tests y contrato frontend) siguiendo el patrón `mod/tsk/tsk`. | [`skills/fastapi-crud`](skills/fastapi-crud) |
| `nestjs-crud` | NestJS 12 / Prisma 7 | Genera o amplía un CRUD completo (modelo Prisma multi-archivo, migración con índices trigram, DTOs, filtro, servicio, controller, módulo, tests y contrato) siguiendo el patrón `src/mod/tsk/tsk`. | [`skills/nestjs-crud`](skills/nestjs-crud) |
| `angular-crud` | Angular 22 | Genera o amplía un CRUD completo (tipos, servicio TanStack Query, rutas, listado, formulario, detalle, página, i18n, exportación y tests Vitest) siguiendo `src/app/mod/tsk/tsk`. | [`skills/angular-crud`](skills/angular-crud) |
| `react-crud` | React 19 / Vite | Genera o amplía un CRUD completo (tipos, servicio TanStack Query, listado, formulario, detalle, página, i18n, exportación y tests Vitest) siguiendo el patrón `tsk`. | [`skills/react-crud`](skills/react-crud) |
| `vue-crud` | Vue 3.5 / Vite | Genera o amplía un CRUD completo (tipos, servicio TanStack Query, listado, formulario, detalle, página, i18n, exportación y tests Vitest) siguiendo el patrón `tsk`. | [`skills/vue-crud`](skills/vue-crud) |
| `data-export-csv-xml` | TypeScript / Angular / React / Vue | Genera arquitecturas limpias y modulares para exportar listados HTTP GET a CSV (RFC 4180 nativo) y XML (`fast-xml-parser` con carga dinámica). | [`skills/data-export-csv-xml`](skills/data-export-csv-xml) |
| `indent-two-spaces` | Multi-stack (Python / TS / HTML / CSS) | Aplica y exige indentación uniforme de 2 espacios en backend y frontend de todo el proyecto. | [`skills/indent-two-spaces`](skills/indent-two-spaces) |
| `sync-project-docs` | Documentación / Agentes | Mantiene sincronizados `README.md` y `AGENTS.md` estrictamente con los cambios trabajados en la sesión. | [`skills/sync-project-docs`](skills/sync-project-docs) |

## Instalación y descarga

### Con `npx skills` (recomendado)

Instalar **todas** las skills en tu proyecto:

```bash
npx skills add devsys-code/ai-skills
```

Instalar **una skill específica**:

```bash
npx skills add devsys-code/ai-skills --skill django-crud
npx skills add devsys-code/ai-skills --skill react-crud
npx skills add devsys-code/ai-skills --skill data-export-csv-xml
```

### Descarga directa con Git

```bash
git clone https://github.com/devsys-code/ai-skills.git
```

Luego copia la carpeta que necesites desde `skills/<nombre-skill>/` hacia `.agents/skills/` (o el directorio de skills de tu agente).

## Proyectos relacionados

- **Monorepo SaaS Starter 3x3:** [github.com/devsys-code/saas-starter](https://github.com/devsys-code/saas-starter)
- **Portafolio:** [devsys-code.github.io](https://devsys-code.github.io/)

## Licencia

[MIT](LICENSE) © 2026 Daniel Alvarado (DevSys Code)
