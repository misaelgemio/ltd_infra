---
name: yt
description: Atajo para trabajar con YouTube — transcripciones, resúmenes, comentarios, canales y playlists. Usar cuando el usuario escriba /yt, pase una URL de YouTube o pida transcribir, resumir o analizar un video, canal o playlist.
---

# yt — agente de YouTube

Uso: `/yt <url o consulta> [acción]`

## Acciones

Interpretar el argumento y elegir la acción:

- **URL de video** (sin acción): transcripción + resumen (puntos clave, con marcas de tiempo).
- `transcript`: transcripción completa.
- `resumen`: resumen ejecutivo breve.
- `comentarios`: comentarios principales y sentimiento general.
- `canal`: información y videos recientes del canal.
- `playlist`: lista de videos y resumen de cada uno.
- `audit`: auditoría de canal o SEO del video.

## Cómo ejecutarlo

1. Usar primero las skills del plugin **TubeAlfred YouTube** (`youtube-transcript`, `youtube-video`, `youtube-comments`, `youtube-channels`, `youtube-playlist`, `youtube-seo-audit`, `youtube-channel-audit`) si están instaladas.
2. Si no están disponibles, probar el plugin **YouTube Transcriber** o `yt-dlp` para obtener subtítulos.
3. Si ninguna vía funciona, decirlo claramente e indicar qué falta instalar; no inventar contenido del video.

## Reglas

- Responder en el idioma del usuario (español por defecto).
- Distinguir lo observado en el video de lo inferido.
- Citar marcas de tiempo cuando existan.
- Es solo lectura: no publicar, comentar ni modificar nada en YouTube.
