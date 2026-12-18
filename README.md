# MH4U EUR – XODOS 2.0

Proyecto de compilación Android ARM64 basado en MH4UltimateDC y el core de Azahar. Esta distribución prepara una aplicación Android dedicada; no es un port independiente del motor de 3DS.

## Qué construye

- APK Android `arm64-v8a` mediante GitHub Actions.
- Aplicación identificada como `com.xodosblip.mh4ueur` y etiquetada `MH4U EUR`.
- Comprobación del APK y de que el core incluye el backend del port.
- No incorpora ROM, CIA, claves ni biblioteca del juego.

## Publicar en un repositorio nuevo

Crea un repositorio vacío en GitHub, por ejemplo `MH4U-EUR-XODOS-2`, y sube el contenido de este ZIP a la rama `main`. No reutilices `MM4G` si quieres mantener el proyecto anterior intacto.

```bash
git init -b main
git add .
git commit -m "MH4U EUR XODOS 2.0"
git remote add origin https://github.com/XODOS-blip/MH4U-EUR-XODOS-2.git
git push -u origin main
```

Luego abre **Actions → MH4U EUR - Android ARM64 → Run workflow**. El APK aparece como artefacto `mh4u-port-android` cuando el trabajo termina correctamente.

## Requisitos para usar tu versión europea

Además del APK, necesitas tu copia propia del juego europeo y su actualización europea v1.1.0. La biblioteca recompilada se genera localmente en un PC con la herramienta documentada por el proyecto original; no se genera en este workflow. Consulta [INSTRUCCIONES-XODOS-ES.md](INSTRUCCIONES-XODOS-ES.md) y [docs/PLAYING.md](docs/PLAYING.md).

## Limitaciones conocidas

- Android está descrito como experimental en el proyecto base.
- No se certifica compatibilidad con Android 16 ni con la tablet T50 hasta probarla físicamente.
- El soporte EUR y el funcionamiento de todas las misiones no están garantizados.
- La compilación del APK no demuestra que el juego europeo ya arranque.

## Créditos y licencia

Este proyecto conserva los avisos, la licencia y el código del proyecto MH4UltimateDC/Azahar. Consulta `LICENSE`, `NOTICE` si está presente y la documentación original antes de redistribuir cambios.
