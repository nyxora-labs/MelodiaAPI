<div align="center">

<img src="assets/readme-hero.svg" alt="MelodíaAPI — una API para integrar servicios" width="100%">

<a href="https://github.com/nyxora-labs"><img src="https://img.shields.io/badge/PART%20OF-NYXORA%20LABS-34285c?style=for-the-badge&logo=github&logoColor=c7b9ff" alt="Part of Nyxora Labs"></a>

# ✦ MelodíaAPI

### Una API para integrar servicios desde bots y aplicaciones.

[Inicio rápido](#-inicio-rápido) · [SDK](packages/sdk/README.md) · [Despliegue](docs/deployment.md) · [Especificación de API](SPEC-api-contract.md)

</div>

---

MelodíaAPI reúne endpoints, un SDK y trabajos en segundo plano para proyectos de bots y aplicaciones. Su objetivo es ofrecer una integración clara con distintos proveedores desde una sola API.

> **Disponibilidad:** cada proveedor ofrece capacidades distintas y puede cambiar. Consulta `/api/status` antes de depender de una integración externa.

## ◈ Qué incluye

- Endpoints versionados bajo `/v1` y documentación OpenAPI 3.1.
- Área para desarrolladores con proyectos, claves, permisos y consumo.
- SDK local en `packages/sdk`.
- Trabajos multimedia asíncronos para OCR, capturas, texto a voz y audio.
- Estado de salud y capacidades para comprobar el servicio.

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

## 📚 Recursos

- Rutas locales: `/reference` (referencia interactiva) · `/openapi.json` (esquema OpenAPI)
- [SDK: ejemplos y tipos](packages/sdk/README.md)
- [Despliegue, configuración y rollback](docs/deployment.md)
- [Mapa de capacidades](CAPABILITY-MAP.md)
- [Auditoría y evidencias](docs/audit-20261011.md)
- [Especificación del contrato](SPEC-api-contract.md)

## Contribuir

Abre un issue con el caso de uso o el problema, incluyendo pasos para reproducirlo. No publiques claves, tokens ni enlaces temporales de resultados.

## Licencia

Consulta [LICENSE](LICENSE) antes de usar o redistribuir el proyecto.
