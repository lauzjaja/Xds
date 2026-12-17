# AuraWave para Android

Este proyecto empaqueta el reproductor AuraWave HTML en una app Android mediante WebView y AndroidX WebKit.

## Para compilar desde un celular (sin Android Studio)

Se puede compilar en la nube con GitHub Actions; el celular solo necesita navegador e Internet.

1. Creá una cuenta gratuita en https://github.com/ e iniciá sesión.
2. Creá un repositorio nuevo, por ejemplo `AuraWave-APK`.
3. En el repositorio, usá **Add file > Upload files** y subí el archivo `AuraWave_Android_Studio.zip` (sin descomprimirlo). También subí este archivo de workflow en la ruta `.github/workflows/build-apk.yml`.
4. Abrí la pestaña **Actions**, elegí **Build AuraWave APK** y tocá **Run workflow**.
5. Esperá a que termine la ejecución. Abrí la ejecución completada y buscá **Artifacts**.
6. Descargá `AuraWave-APK.zip`, descomprimilo en el teléfono y abrí `app-debug.apk` para instalarlo.
7. Si Android lo pide, permití instalar aplicaciones desde el navegador o administrador de archivos que estés usando.

> El APK generado es de depuración (debug), suficiente para instalar y probar en tu teléfono. No está firmado para publicación en Play Store.

## Compilar con Android Studio

Abrí esta carpeta en Android Studio y ejecutá `assembleDebug` o usá **Build > Build APK(s)**.

## Contenido
- Interfaz AuraWave y sus temas/configuración.
- Selector Android para importar archivos de audio y videos MP4.
- Almacenamiento local web (IndexedDB y localStorage) dentro de la app.
- Ícono y nombre AuraWave.
