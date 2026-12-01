# AIM LAB FF — proyecto Android

Este paquete contiene el prototipo web y la configuración de Capacitor para generar una aplicación Android.

## Compilar desde un celular usando GitHub Actions (sin PC)

1. Iniciá sesión o creá una cuenta en https://github.com/.
2. En GitHub, creá un repositorio nuevo. Podés llamarlo `aim-lab-ff`.
3. Desde el navegador del celular, abrí el repositorio y elegí **Add file → Upload files**.
4. Subí el contenido de este ZIP (no subas el ZIP como un único archivo): `package.json`, `capacitor.config.json`, la carpeta `www`, `assets`, `.gitignore` y la carpeta `.github` completa.
5. Confirmá con **Commit changes**.
6. En el repositorio, abrí la pestaña **Actions**. Si aparece una advertencia para habilitar workflows, aceptala.
7. Elegí **Build AIM LAB FF APK** → **Run workflow** → **Run workflow**.
8. Esperá a que termine el trabajo. Si queda verde, abrí esa ejecución y bajá el artefacto `AIM-LAB-FF-debug-APK`.
9. Descomprimí el artefacto descargado y encontrarás `app-debug.apk`. Abrilo en tu Moto E15 para instalarlo.

## Importante

- Este proceso compila una APK de depuración (`debug`), útil para instalar y probar; todavía no es una versión firmada de publicación para Play Store.
- La primera compilación puede tardar varios minutos.
- Si la ejecución falla, no adivines ni cambies archivos al azar: compartí el texto del error o una captura y revisamos el fallo.
- La app es independiente: no lee ni modifica Free Fire, no automatiza disparos y no garantiza resultados ni ausencia de baneos.
