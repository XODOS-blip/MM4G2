# MH4U EUR – XODOS 2.0 (Android ARM64)

## A. Subirlo como proyecto nuevo desde Termux

1. Crea en GitHub un repositorio vacío llamado `MH4U-EUR-XODOS-2`. No marques README, licencia ni `.gitignore`.
2. Extrae este ZIP en una carpeta nueva, sin mezclarlo con `FNFmando`, `MM4G` ni otros proyectos.
3. Desde la carpeta extraída ejecuta:

```bash
git init -b main
git add .
git commit -m "MH4U EUR XODOS 2.0"
git remote add origin https://github.com/XODOS-blip/MH4U-EUR-XODOS-2.git
git push -u origin main
```

Si GitHub te indica que el repositorio ya contiene commits, detente y revisa el repositorio; no uses `--force`.

## B. Compilar APK

1. Abre **Actions** en el repositorio.
2. Selecciona **MH4U EUR - Android ARM64**.
3. Pulsa **Run workflow**.
4. Si termina en verde, abre la ejecución y descarga el artefacto `mh4u-port-android`.
5. El APK se compila para `arm64-v8a`. Sin los tres secretos de firma, se utiliza una clave temporal de depuración; para instalar una compilación posterior quizá debas desinstalar la anterior.

## C. Juego y actualización europeos

Mantén en tu PC tu copia propia del juego europeo y la actualización EUR v1.1.0 (`0004000E00126100`). Deben corresponder a la misma región. La biblioteca recompilada se genera en Windows siguiendo `docs/PLAYING.md` y las herramientas del proyecto original. No subas el juego, CIA, claves, biblioteca recompilada ni archivos de `build/` a GitHub.

La ruta indicada por la documentación base para Android es `build/game/recomp/android/0004000000126100.so`. Conserva ese archivo localmente.

## D. Límites

El APK contiene la aplicación y el core modificado, no el juego. Android es experimental en el proyecto base. La compatibilidad con Android 16/T50 y la ejecución completa de la versión EUR deben probarse; este ZIP no puede garantizarlo.
