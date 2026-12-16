TRADING ACADEMY — PRIMERA VERSION

CONTENIDO
- index.html: estructura de la aplicación.
- styles.css: diseño adaptable para móvil.
- app.js: lecciones, cuestionarios y progreso local.

PROBAR SIN INTERNET
1. Descomprime la carpeta.
2. Abre index.html en Chrome, Edge o Firefox.
3. Una vez cargada, la aplicación funciona localmente. El progreso se guarda en el almacenamiento del navegador.
4. Para editar, abre la carpeta con Visual Studio Code.

CREAR APK ANDROID CON CAPACITOR
Requisitos: Windows, Node.js LTS y Android Studio con Android SDK.
1. Abre una terminal dentro de la carpeta Trading_Academy.
2. Crea package.json:
   npm init -y
3. Instala Capacitor:
   npm install @capacitor/core
   npm install -D @capacitor/cli
4. Inicializa:
   npx cap init
   Nombre: Trading Academy
   App ID: com.tradingacademy.app
   Web directory: www
5. Crea la carpeta web y copia index.html, styles.css y app.js dentro de www.
6. Instala Android:
   npm install @capacitor/android
7. Añade Android:
   npx cap add android
8. Sincroniza:
   npx cap sync android
9. Abre Android Studio:
   npx cap open android
10. En Android Studio, espera la sincronización de Gradle. Selecciona Build > Build Bundle(s) / APK(s) > Build APK(s).
11. Android Studio mostrará dónde guardó el APK. Pasa ese archivo a tu teléfono e instálalo. Android puede pedir autorización para instalar aplicaciones de esa fuente.

CADA VEZ QUE MODIFIQUES LOS ARCHIVOS:
- Copia los tres archivos actualizados a www.
- Ejecuta: npx cap sync android
- Vuelve a generar el APK desde Android Studio.

NOTAS
- Esta es una primera versión educativa, no una plataforma de inversión.
- Los ejercicios son conceptuales y no se conectan a mercados ni a cuentas reales.
- El APK de prueba no es lo mismo que una versión firmada para publicar en una tienda.
- Para compilar iOS necesitarás macOS y Xcode.
