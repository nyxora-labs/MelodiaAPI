<p align="center"><img src="assets/readme-hero.svg" alt="MelodíaAPI — un punto de integración" width="100%"></p>
<div align="center">
<a href="https://github.com/nyxora-labs"><img src="https://img.shields.io/badge/Part%20of-Nyxora%20Labs-33255d?style=flat-square&logo=github&logoColor=white" alt="Part of Nyxora Labs"></a>

# ◈ MelodíaAPI

**Una entrada para muchas posibilidades.**

API para integrar funciones de proveedores en bots y aplicaciones.

[Conocerla](#-lo-que-conecta)　·　[Iniciar](#-inicio-rápido)　·　[SDK](packages/sdk/README.md)　·　[Contrato](SPEC-api-contract.md)
</div>

---

## ✦ Lo que conecta

MelodíaAPI organiza endpoints, un SDK y trabajos en segundo plano para que un bot pueda incorporar funciones sin repetir la integración de cada proveedor.

| Explorar | Integrar | Procesar |
| :--- | :--- | :--- |
| Rutas versionadas y esquema OpenAPI 3.1. | Proyectos, claves, permisos y un SDK local. | OCR, capturas, texto a voz y audio mediante trabajos asíncronos. |

> **Capacidades variables** · Cada proveedor puede cambiar o dejar de responder. Consulta `/api/status` para conocer qué está disponible en tu instancia.


## 🚀 Inicio rápido

**Requisitos:** Node.js 22.12+, PostgreSQL 16 y npm. Redis 7 es necesario si vas a ejecutar workers.

```bash
npm ci
cp .env.example .env
# Configura DATABASE_URL
npm run migrate
npm start
```

Para activar los trabajos en segundo plano, configura Redis y arranca el worker en otra terminal:

```bash
JOBS_ENABLED=1 npm run worker
```

En tu instancia local, abre la ruta `/reference` para explorar los endpoints o `/openapi.json` para importar el contrato en tu herramienta favorita. La URL base depende de tu configuración.

## ◈ Autenticación y consumo

Envía la clave de API en el encabezado:

```http
Authorization: Bearer <tu-clave>
```

No incluyas claves en URLs, capturas, issues ni registros públicos. Las rutas de estado son `/healthz`, `/livez` y `/readyz`; `/api/status` informa las capacidades disponibles.

## ↗ Para seguir

[SDK y ejemplos](packages/sdk/README.md) · [Contrato de API](SPEC-api-contract.md) · [Mapa de capacidades](CAPABILITY-MAP.md) · [Despliegue](docs/deployment.md) · [Issues](https://github.com/nyxora-labs/MelodiaAPI/issues)

En la instancia local, `/reference` abre la referencia interactiva y `/openapi.json` entrega el esquema. Abre un issue con los pasos para reproducir un problema; no compartas claves ni tokens.

<sub>Consulta la <a href="LICENSE">licencia</a> antes de usar o redistribuir el proyecto.</sub>
