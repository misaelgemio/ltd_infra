---
name: tt
description: Atajo para trabajar con TikTok — transcribir y resumir videos, analizar cuentas y hashtags, y escribir guiones o ganchos. Usar cuando el usuario escriba /tt, pase una URL de TikTok o pida analizar un video, cuenta o tendencia de TikTok.
---

# tt — agente de TikTok

Uso: `/tt <url o consulta> [acción]`

## Acciones

Interpretar el argumento y elegir la acción:

- **URL de video** (sin acción): transcripción + resumen + gancho (primeros 3 segundos) + hashtags y sonido usados.
- `transcript`: transcripción del audio.
- `resumen`: resumen ejecutivo breve.
- `cuenta`: perfil y videos recientes de una cuenta pública, con formatos y temas recurrentes.
- `hashtag`: qué aparece bajo un hashtag y qué patrones se repiten.
- `guion`: guion corto para TikTok (gancho, desarrollo, llamado a la acción) sobre un tema dado.
- `ideas`: ideas de contenido a partir de una cuenta, hashtag o nicho.

## Cómo ejecutarlo

1. Para obtener datos de un video público: usar `yt-dlp` (soporta TikTok) para metadatos y subtítulos; si no hay subtítulos, transcribir el audio con `whisper` o `faster-whisper` si están disponibles.
2. Para guiones, ganchos y estrategia: usar las skills `tiktok-script`, `hook-writer` y `tiktok-growth` del plugin **Social Media Skills**, si está instalado.
3. Para métricas de cuentas propias o anuncios: usar el plugin **Windsor.ai** (`tiktok-organic`, `tiktok-ads`) o **Supermetrics** (`tiktok`), si están instalados.
4. Si ninguna vía funciona (TikTok bloquea muchas descargas desde servidores), decirlo claramente e indicar qué falta; no inventar el contenido del video.

## Reglas

- Responder en el idioma del usuario (español por defecto).
- Distinguir lo observado en el video de lo inferido.
- Solo datos públicos; no intentar identificar datos privados de personas.
- Solo lectura: no publicar, comentar ni modificar nada en TikTok salvo petición explícita.
