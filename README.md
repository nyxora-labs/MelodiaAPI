<div align="center">

<img src="assets/readme-hero.svg" alt="MelodíaAPI — discover, connect, build" width="100%">

<a href="https://github.com/nyxora-labs"><img src="https://img.shields.io/badge/PART%20OF-NYXORA%20LABS-34285c?style=for-the-badge&logo=github&logoColor=c7b9ff" alt="Part of Nyxora Labs"></a>

# ✦ MelodíaAPI

### APIs para bots y aplicaciones. Un solo punto de integración; varios proveedores.

**Búsqueda · IA · Utilidades · Multimedia · Cuentas · Jobs**

<a href="https://github.com/nyxora-labs/MelodiaAPI/stargazers"><img src="https://img.shields.io/github/stars/nyxora-labs/MelodiaAPI?style=flat-square&color=8b78d8&logo=github" alt="GitHub stars"></a>
<img src="https://img.shields.io/badge/Node.js-%E2%89%A522.12-43853d?style=flat-square&logo=node.js&logoColor=white" alt="Node.js 22.12 or newer">
<img src="https://img.shields.io/badge/PostgreSQL-16-4169e1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL 16">
<img src="https://img.shields.io/badge/Redis-7-dc382d?style=flat-square&logo=redis&logoColor=white" alt="Redis 7 for workers">

</div>

---

> **MelodíaAPI** reúne servicios para desarrolladores de bots y aplicaciones: endpoints, SDK, proyectos, consumo y trabajos en segundo plano. Las capacidades de cada proveedor pueden variar; consulta el estado antes de depender de un servicio externo.

## ✦ Empieza aquí

**Requisitos:** Node.js 22.12+, PostgreSQL 16 y npm. Redis 7 se necesita para los workers. La imagen Docker usa Node.js 24.

```bash
npm ci
cp .env.example .env
# Configura DATABASE_URL
npm run migrate
npm start
```

Para activar los trabajos en segundo plano, configura Redis y ejecuta:

```bash
JOBS_ENABLED=1 npm run worker
```

## ◈ Interfaces

| Ruta | Para qué sirve |
|:--|:--|
| `/developers` | Proyectos, claves, permisos, consumo y facturación |
| `/reference` | Documentación interactiva de la API |
| `/openapi.json` | Esquema OpenAPI 3.1 para integrar clientes |
| `/v1` | Endpoints versionados |
| `/api/status` | Capacidades locales y estado reportado por proveedores |
| `/healthz` · `/livez` · `/readyz` | Estado del proceso y dependencias |

### Autenticación

Envía la clave en el encabezado `Authorization: Bearer <clave>`. **No pongas claves en URLs, capturas, issues ni logs públicos.**

## ◈ Trabajos multimedia

OCR, capturas, TTS y audio pueden ejecutarse como trabajos asíncronos mediante BullMQ.

1. Crea un trabajo con `/v1/jobs`.
2. Consulta su estado en `/v1/jobs/:id`.
3. Descarga el resultado mediante el `fileUrl` temporal firmado que devuelve la API.

Protege esos enlaces como credenciales: su validez y duración son limitadas. Las rutas anteriores, como `/tools`, `/search` y `/download`, siguen disponibles.

## ◈ Cuotas y consumo

La reserva de capacidad es atómica. La operación solo consume créditos cuando finaliza con una respuesta **2xx**; los errores y las cancelaciones liberan la reserva. Los pesos son configurables y el valor predeterminado es **1 crédito por operación**.

## ◈ SDK

Para probar el SDK local del repositorio:

```bash
npm install ./packages/sdk
```

Revisa [ejemplos y tipos](packages/sdk/README.md). El SDK usa encabezados, deadlines, `AbortSignal`, jobs y archivos firmados. **No reintenta automáticamente solicitudes POST.**

## ◈ Comprobaciones

```bash
npm run check
npm test
npm run test:integration
npm audit
```

Las pruebas de integración requieren una base PostgreSQL dedicada y Redis. Por defecto se documentan PostgreSQL en el puerto `5548` y Redis en `6388`; puedes cambiarlos con `TEST_DATABASE_URL` y `TEST_REDIS_URL`. Cada prueba crea y elimina únicamente su propio schema o prefijo de datos.

- `/healthz` y `/livez` indican si el proceso está activo.
- `/readyz` comprueba base de datos, schema y Redis.
- `/api/status` informa capacidades locales y datos conocidos de proveedores.

> **Un servidor saludable no garantiza que un proveedor externo pueda resolver o descargar cada contenido.** Valida las capacidades que usa tu integración.

## ◈ Integraciones opcionales

**Stripe** y **Spotify Direct** son opt-in. Stripe requiere credenciales y precios configurados; las pruebas no crean pagos reales. Spotify Direct requiere instalar y configurar Zotify; no viene incluido en la imagen predeterminada.

## ◈ Documentación

- [Cambios y evidencias de auditoría](docs/audit-20261011.md)
- [Despliegue, configuración y rollback](docs/deployment.md)
- [SDK: ejemplos y tipos](packages/sdk/README.md)

---

<div align="center">

**MelodíaAPI**　·　*Una integración más clara para los proyectos que estás construyendo.*

<sub>Parte del ecosistema Nyxora Labs · Código abierto con cuidado. ✨</sub>

</div>
