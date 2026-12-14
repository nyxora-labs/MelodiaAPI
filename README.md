<p align="center"><img src="assets/readme-hero.svg" alt="MelodíaAPI — API para bots y aplicaciones" width="100%"></p>
<div align="center">
<a href="https://github.com/nyxora-labs"><img alt="Part of Nyxora Labs" src="https://img.shields.io/badge/Part%20of-Nyxora%20Labs-33255d?style=flat-square&logo=github&logoColor=white"></a>

# ◈ MelodíaAPI

**De una idea de comando a una integración utilizable.**

Catálogo de rutas · OpenAPI · claves por proyecto · SDK · trabajos multimedia

[Primer uso](#-ejecutar-localmente) · [Consultar la API](#-primera-petición) · [SDK](#-usar-el-sdk) · [Referencia](#-documentación)
</div>

## ✨ Para qué sirve

MelodíaAPI organiza funciones de búsqueda, anime, música, imágenes y herramientas multimedia para desarrolladores de bots y aplicaciones. El catálogo está en [`src/settings.json`](src/settings.json); las rutas versionadas se documentan en `/reference` y `/openapi.json` de tu instancia.

| Consultar | Desarrollar | Procesar |
| :--- | :--- | :--- |
| Buscar capacidades y rutas disponibles. | Consumir `/v1` con una clave y el SDK. | Enviar trabajos asíncronos de OCR, captura, audio o texto a voz. |

> [!IMPORTANT]
> Los proveedores externos cambian y algunas funciones requieren configuración propia. Comprueba `/api/status` antes de integrar una capacidad; una ruta documentada no implica que todos los proveedores estén disponibles en tu despliegue.

## 🚀 Ejecutar localmente

**Requisitos:** Node.js 22.12+, npm y PostgreSQL 16. Redis 7 se usa para los workers. El servidor escucha por defecto en `127.0.0.1:4000`.

```bash
git clone https://github.com/nyxora-labs/MelodiaAPI.git
cd MelodiaAPI
npm ci
cp .env.example .env
# Configura DATABASE_URL y los secretos requeridos en .env
npm run migrate
npm start
```

En otra terminal:

```bash
curl http://127.0.0.1:4000/healthz
curl http://127.0.0.1:4000/api/status
```

Para trabajos en segundo plano, configura Redis y ejecuta `JOBS_ENABLED=1 npm run worker` en otra terminal. La [guía de despliegue](docs/deployment.md) cubre configuración de producción y recuperación.

## 🔑 Primera petición

Con `API_AUTH_MODE=required` (valor del archivo de ejemplo), presenta una clave válida en el encabezado. Sustituye los valores por los de tu instancia:

```bash
curl -H "Authorization: Bearer $MELODIA_API_KEY" \
  "http://127.0.0.1:4000/v1/search/youtube?q=mi%20cancion"
```

La ruta y la respuesta dependen de la capacidad activa. Explora `/reference` para parámetros y respuestas, y `/openapi.json` para importar el contrato. No publiques claves en URLs, issues o capturas.

## 📦 Usar el SDK

El paquete vive en [`packages/sdk`](packages/sdk/). Instálalo desde el repositorio en tu proyecto Node.js y señala tu instancia local:

```bash
npm install /ruta/a/MelodiaAPI/packages/sdk
```

```js
import { MelodiaClient } from "@melodiabl/sdk";

const api = new MelodiaClient({
  apiKey: process.env.MELODIA_API_KEY,
  baseUrl: "http://127.0.0.1:4000",
});
const videos = await api.get("/v1/search/youtube", { q: "mi canción" });
console.log(videos);
```

El SDK también ofrece `createJob`, `waitForJob` y `download` para resultados multimedia. [Ejemplo de trabajos y manejo de archivos](packages/sdk/README.md).

## 🧭 Documentación

[Referencia interactiva: `/reference`](docs/deployment.md) · [SDK](packages/sdk/README.md) · [Contrato de rutas](SPEC-api-contract.md) · [Mapa de capacidades](CAPABILITY-MAP.md) · [Configuración](.env.example) · [Issues](https://github.com/nyxora-labs/MelodiaAPI/issues)

Para un problema reproducible, incluye la ruta, el estado HTTP y los pasos, sin claves ni datos personales. [Licencia MIT](LICENSE).
