# BeatCut AI

Aplicación Android en Kotlin + Jetpack Compose para edición de video sincronizada al ritmo musical.

## Características
- **Detección de Beats (`BeatDetector.kt`)**: Decodifica audio con `MediaExtractor` + `MediaCodec`, calcula energía RMS y detecta picos de ritmo y BPM.
- **Sincronización de Clips (`ClipSynchronizer.kt`)**: Ajusta la duración de cada clip al intervalo entre beats y exporta con AndroidX Media3 `Transformer`.
- **Efectos Retro / Glitch (`RetroGlitchEffects.kt`)**: Shaders OpenGL ES 2.0 (`Retro VHS`, `RGB Glitch`, `Cyber Neon`).
- **Compilación automática de APK**: Configurada en `.github/workflows/android.yml` mediante GitHub Actions.
