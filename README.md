# Marble Run 3D — 10 prototipos de reel vertical

Diez **vídeos de prueba** (9:16, 1080×1920, 30 fps, ~34 s) de la carrera diaria de canicas 3D.
Todos comparten el mismo montaje base (3D + captura real del juego) y se diferencian en **guion, enfoque, voz y estilo tipográfico**.

## Formato
- Resolución: 1080×1920 (vertical / Reels, TikTok, Shorts)
- Duración: 34,2 s · 30 fps · H.264 + AAC 48 kHz
- Voz: **Kokoro-82M TTS** (modelo neuronal local, español) — 3 voces, distintas velocidades
- Música: base sintetizada (128 / 138 / 145 BPM) + SFX, mezclada con ducking bajo la voz
- Subtítulos cinéticos en ASS con pop-scale y acentos de color

## Variantes

| # | Archivo | Enfoque | Voz (Kokoro) | Música | Acento |
|---|---------|---------|--------------|--------|--------|
| 01 | `01_reto_directo.mp4` | Reto directo: "¿Tu foto puede ganar?" | em_alex · 1.02× | 138 BPM | Amarillo |
| 02 | `02_narrador.mp4` | Narrador deportivo | em_santa · 1.06× | 145 BPM | Naranja |
| 03 | `03_tutorial.mp4` | Tutorial paso a paso | ef_dora · 0.98× | 128 BPM | Cian |
| 04 | `04_trailer.mp4` | Tráiler épico | em_alex · 0.90× | 128 BPM | Blanco |
| 05 | `05_pov.mp4` | POV en primera persona | ef_dora · 1.08× | 145 BPM | Rosa |
| 06 | `06_lista.mp4` | Lista rápida "3 cosas" | em_santa · 1.10× | 138 BPM | Verde |
| 07 | `07_preguntas.mp4` | Preguntas encadenadas | ef_dora · 1.00× | 128 BPM | Amarillo |
| 08 | `08_noticias.mp4` | Última hora / noticias | em_santa · 0.96× | 138 BPM | Rojo |
| 09 | `09_humor.mp4` | Humor seco | em_alex · 1.12× | 145 BPM | Naranja |
| 10 | `10_motivacional.mp4` | Motivacional | ef_dora · 0.94× | 128 BPM | Cian |

## Estructura común (misma base visual)
1. **0–5,4 s** — Hook: los 6 participantes con foto y nombre sobre canicas 3D.
2. **5,4–9,9 s** — "Cada comentario = una canica": tarjetas de comentario reales.
3. **9,9–17,8 s** — Carrera real del juego (físicas, adelantamientos, caídas).
4. **17,8–19,4 s** — Cruce de meta.
5. **19,4–22,6 s** — Ganador (@dani) en plano 3D.
6. **22,6–26,6 s** — Premio: perfil etiquetado 24 h + podio.
7. **26,6–34,2 s** — CTA: comenta y entra en la próxima carrera.

## Pipeline
- **Blender 5.3** (API Python headless): escena 3D de canicas con la foto impresa, cámara animada y DOF.
- **Chrome headless + puppeteer-core**: captura determinista del juego real (fotograma a fotograma, 1080×1920).
- **Kokoro-82M**: voz en off en español.
- **Pillow / numpy + ffmpeg**: composición, música, subtítulos ASS y encode final.

## Notas
- Los participantes y sus fotos son ficticios (generados para el prototipo).
- Son versiones de prueba: comparten montaje y cambian guion/voz/estilo, pensadas para elegir dirección antes de producir una versión final.
