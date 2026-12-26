# Server-Side GTM on Render

Minimal Dockerfile wrapping Google's official server-side Google Tag Manager container image (`gcr.io/cloud-tagging-10302018/gtm-cloud-image:stable`) for deployment on Render.

Configure via environment variables in Render (never commit secrets here):
- `CONTAINER_CONFIG`: Base64 container config string from GTM Server container ("Manually provision tagging server")
- `RUN_AS_PREVIEW_SERVER`: Set to `true` on the preview server instance only
- `PREVIEW_SERVER_URL`: URL of the preview server, set on the live tagging server
