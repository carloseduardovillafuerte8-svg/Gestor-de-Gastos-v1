# Mis gastos (Android)

App de gestión de gastos. Contenedor Android (Kotlin + WebView) que lleva dentro la web en `app/src/main/assets/index.html`.

## Generar el APK con GitHub (sin instalar nada)
1. Crea un repositorio nuevo en github.com y sube todo el contenido de esta carpeta (incluida `.github`).
2. Ve a la pestaña **Actions**: el flujo "Build APK" arranca solo con cada subida (o pulsa *Run workflow*).
3. Cuando termine (unos 5 minutos), abre **Releases** en la página del repositorio y descarga `MisGastos.apk`.
   También queda en la ejecución del flujo, en *Artifacts > MisGastos-apk*.
4. Instálalo en el celular (permite "instalar apps de fuentes desconocidas").

## Con Android Studio
Open > esta carpeta > Build > Build APK(s).
