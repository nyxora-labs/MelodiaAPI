<p align="center"><img src="assets/readme-hero.svg" width="100%" alt="MelodíaAPI, rutas de búsqueda y multimedia para bots"></p>
<div align="center">
<h1>♫ MelodíaAPI</h1>
<p><strong>Una petición desde tu bot. Una respuesta que podés usar.</strong></p>
<p>API multiproveedor con rutas versionadas, referencia interactiva y SDK para bots y aplicaciones.</p>
<p><img src="https://img.shields.io/badge/Node.js-22.12%2B-b384a8?style=flat-square" alt="Node.js 22.12+"> <img src="https://img.shields.io/badge/OpenAPI-3.1-7a6dbb?style=flat-square" alt="OpenAPI 3.1"> <img src="https://img.shields.io/badge/license-MIT-c48c6c?style=flat-square" alt="MIT"></p>
<p><a href="#catalogo">Rutas</a> · <a href="#instalar">Instalar</a> · <a href="#peticion">Primera petición</a> · <a href="#sdk">SDK</a></p>
<sub><a href="https://github.com/nyxora-labs">Part of Nyxora Labs</a></sub>
</div>

---

<p align="center"><img src="assets/readme-request.svg" width="100%" alt="Ejemplo ilustrativo de una petición GET desde un bot y una respuesta JSON"></p>

```http
GET /v1/search/youtube?q=mi%20cancion
Authorization: Bearer <tu-clave>
```

La imagen muestra el recorrido de una petición; no es la respuesta exacta de un proveedor. Tu instancia publica el contrato en `/openapi.json` y una referencia interactiva en `/reference`.

<a id="catalogo"></a>
## Encontrá la ruta para tu comando

| Querés construir… | Empezá por… |
| :-- | :-- |
| 🔎 Una búsqueda | `GET /v1/search/youtube?q=…` y la categoría Búsqueda en `/reference` |
| 🎬 Un comando de anime | La categoría Anime en `/reference` |
| 🎧 Una tarea multimedia | Los trabajos de `/v1/jobs` y el worker |
| 🧩 Una integración propia | [El SDK](#sdk) y `/openapi.json` |

El catálogo visible vive en [`src/settings.json`](src/settings.json). Consultá `/api/status` para conocer el estado de tu instancia antes de integrar una ruta.

> [!IMPORTANT]
> Las rutas externas dependen de proveedores que pueden cambiar o requerir configuración. Que una ruta aparezca documentada no garantiza que el proveedor esté disponible en tu despliegue.

<a id="instalar"></a>
## Ejecutar localmente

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

<a id="peticion"></a>
## 03 — Primera petición

Con `API_AUTH_MODE=required` (valor del archivo de ejemplo), necesitas una clave válida. En una instancia local con `WEB_REGISTRATION=1`, crea una cuenta en `/register`, inicia sesión en `/login` y crea la clave desde la sesión mediante `POST /me/api-keys` (con una etiqueta en `label`). El secreto `apiKey` se muestra **una sola vez**: guárdalo fuera del repositorio y asígnalo a `MELODIA_API_KEY` en tu entorno.

Después haz la petición. Sustituye los valores por los de tu instancia:

```bash
curl -H "Authorization: Bearer $MELODIA_API_KEY" \
  "http://127.0.0.1:4000/v1/search/youtube?q=mi%20cancion"
```

La ruta y la respuesta dependen de la capacidad activa. Explora `/reference` para parámetros y respuestas, y `/openapi.json` para importar el contrato. No publiques claves en URLs, issues o capturas.

### Cómo leer la respuesta

Una petición versionada devuelve un sobre JSON con `success`, `data` y `meta`. Cuando hay un error, devuelve `success: false` y un objeto `error`. Este es un **esquema ilustrativo**; los datos concretos dependen de la ruta:

```json
{
  "success": true,
  "data": "...",
  "meta": { "requestId": "...", "creditsUsed": 0 }
}
```

Conserva `requestId` cuando reportes un problema. El servicio puede responder `429` por límite de peticiones, `502` ante fallos de un proveedor o `503` si la capacidad no está disponible.

<a id="sdk"></a>
## 04 — Usar el SDK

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

## 05 — Trabajos multimedia

Una operación costosa puede crear un trabajo y devolver un ID. Consulta su estado con `waitForJob`; después descarga el resultado desde un enlace firmado:

```js
const job = await api.createJob("youtube-audio", { url: "https://example.com/video" });
const result = await api.waitForJob(job.id);
const response = await api.download(result.fileUrl);
```

El ejemplo muestra el flujo del [SDK](packages/sdk/README.md); usa una URL y una capacidad admitidas en tu instancia. El enlace firmado no necesita tu clave de API. Los trabajos requieren worker y servicios configurados.

## 06 — Diagnóstico rápido

<details>
<summary><strong>El servidor no está listo</strong></summary>

Comprueba PostgreSQL, `DATABASE_URL` y `GET /readyz`. Si usas trabajos, revisa Redis y el proceso worker.

</details>

<details>
<summary><strong>La API responde 401 o 403</strong></summary>

Revisa `API_AUTH_MODE`, la clave del proyecto y el encabezado `Authorization: Bearer …`. No incluyas la clave en la URL.

</details>

<details>
<summary><strong>Una ruta externa falla</strong></summary>

Consulta `/api/status`, identifica el proveedor afectado y guarda el `requestId`. Una integración puede fallar aunque el servidor principal esté sano.

</details>

## 07 — Para quienes contribuyen

El catálogo editable vive en [`src/settings.json`](src/settings.json); el contrato de rutas en [SPEC-api-contract.md](SPEC-api-contract.md). Podés ejecutar `npm run check` y `npm test` antes de abrir un PR. Incluí la ruta, la respuesta esperada, el código HTTP observado y un `requestId` sin secretos.

## 08 — Documentación

Referencia interactiva: `/reference` en tu instancia · [SDK](packages/sdk/README.md) · [Contrato de rutas](SPEC-api-contract.md) · [Mapa de capacidades](CAPABILITY-MAP.md) · [Configuración](.env.example) · [Issues](https://github.com/nyxora-labs/MelodiaAPI/issues)

Para un problema reproducible, incluye la ruta, el estado HTTP y los pasos, sin claves ni datos personales. [Licencia MIT](LICENSE).
