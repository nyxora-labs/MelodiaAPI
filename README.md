<p align="center"><img src="assets/readme-hero.svg" width="100%" alt="MelodíaAPI: de una consulta del bot a una respuesta de API"></p>

<div align="center">

<h1>◈ MELODÍAAPI</h1>

<sub>✳ ᴅɪꜱᴄᴏᴠᴇʀ　/　ʀᴇǫᴜᴇꜱᴛ　/　ʙᴜɪʟᴅ ✳</sub>

<h3>Una entrada para los comandos de tus bots.</h3>

<p><img alt="Descubre rutas. Conecta tus bots. Construye." src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&pause=1000&color=D19ACA&center=true&vCenter=true&width=530&height=42&lines=Descubre+rutas.;Conecta+tus+bots.;Construye."></p>

<p>Búsqueda, anime y herramientas multimedia detrás de rutas versionadas, una referencia interactiva y un SDK.</p>

<p><img alt="Node.js 22.12 o superior" src="https://img.shields.io/badge/Node.js-22.12%2B-b384a8?style=for-the-badge"> <img alt="OpenAPI 3.1" src="https://img.shields.io/badge/OpenAPI-3.1-7a6dbb?style=for-the-badge"> <img alt="Licencia MIT" src="https://img.shields.io/badge/license-MIT-c48c6c?style=for-the-badge"></p>

<a href="#catalogo">EXPLORAR ↓</a>　·　<a href="#instalar">INSTALAR ↓</a>　·　<a href="#peticion">HACER UNA PETICIÓN ↓</a>　·　<a href="#sdk">SDK ↓</a>

<sub><a href="https://github.com/nyxora-labs">Part of Nyxora Labs</a></sub>

</div>

## 00 — De una idea a una respuesta

Una misma instancia te permite descubrir capacidades, consultar rutas versionadas y manejar trabajos de audio o imagen. La referencia interactiva de **tu propia instalación** está en `/reference`; `/openapi.json` expone el contrato para importar en otras herramientas.

| `01` DESCUBRE | `02` CONSULTA | `03` INTEGRA |
| :-- | :-- | :-- |
| Abre `/reference` para ver rutas y parámetros. | Envía `GET /v1/search/youtube?q=mi%20cancion` con tu clave. | Usa `data` y `requestId` en tu aplicación. |

```http
GET /v1/search/youtube?q=mi%20cancion
Authorization: Bearer <tu-clave>
```

> [!TIP]
> Para empezar, revisá el estado en `/api/status`, elegí una ruta en `/reference` y recién entonces integrala en tu bot. El proveedor configurado determina qué datos devuelve.

## ✳ Qué podés construir

MelodíaAPI organiza funciones de búsqueda, anime, música, imágenes y herramientas multimedia para desarrolladores de bots y aplicaciones. El catálogo está en [`src/settings.json`](src/settings.json); las rutas versionadas se documentan en `/reference` y `/openapi.json` de tu instancia.

| Consultar | Desarrollar | Procesar |
| :--- | :--- | :--- |
| Buscar capacidades y rutas disponibles. | Consumir `/v1` con una clave y el SDK. | Enviar trabajos asíncronos de OCR, captura, audio o texto a voz. |

> [!IMPORTANT]
> Los proveedores externos cambian y algunas funciones requieren configuración propia. Comprueba `/api/status` antes de integrar una capacidad; una ruta documentada no implica que todos los proveedores estén disponibles en tu despliegue.

<a id="catalogo"></a>
## 01 — Explora el catálogo

El catálogo actual reúne rutas de **anime**, **búsqueda**, **YouTube**, **descargas**, **imágenes**, **herramientas** y otras categorías. [`src/settings.json`](src/settings.json) contiene las entradas visibles; `/openapi.json` describe los contratos versionados de la instancia.

| Si estás construyendo… | Empieza por… |
| :--- | :--- |
| Un comando de búsqueda para un bot | `GET /v1/search/youtube?q=…` |
| Un comando de anime | La categoría Anime en `/reference`. |
| Una función multimedia que tarda más | Los trabajos de `/v1/jobs` y el worker. |

Las rutas externas dependen del proveedor. El estado de una categoría no reemplaza una comprobación real de la ruta que tu bot usará.

<a id="instalar"></a>
## 02 — Ejecutar localmente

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
