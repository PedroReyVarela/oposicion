# Test Auxiliar Administrativo

App de preguntas tipo test para estudiar la oposición de Auxiliar Administrativo del SCS. Tiene dos perfiles, Pedro y Diana, y cada uno lleva su progreso por separado. Las 300 preguntas vienen del listado definitivo de la estabilización 2022 y están agrupadas en 19 temas.

Funciona sin conexión. Todo va dentro (preguntas, fuentes e iconos), así que una vez instalada no necesita Internet. El progreso se guarda en el propio móvil.

## Opción 1: instalarla desde Chrome (la más rápida)

La carpeta `docs` es la app web tal cual. La subo a GitHub y activo GitHub Pages:

```
git init
git add .
git commit -m "app de test"
git branch -M main
git remote add origin https://github.com/USUARIO/test-oposiciones.git
git push -u origin main
```

Luego en el repo voy a Settings > Pages, en "Build and deployment" elijo "Deploy from a branch", rama `main` y carpeta `/docs`. A los dos minutos más o menos queda en `https://USUARIO.github.io/test-oposiciones/`.

En el móvil abro esa dirección en Chrome, menú de los tres puntos y "Instalar aplicación" (o "Añadir a pantalla de inicio"). Sale con su icono como una app más y ya funciona en modo avión.

## Opción 2: el APK

Con el mismo `git push` se lanza solo el flujo `.github/workflows/apk.yml`, que compila el APK en los servidores de GitHub. Tarda unos 5 minutos. Cuando acaba, el APK está en la pestaña Releases del repo como `test-aux-adm.apk` (release "ultima").

Lo descargo desde el móvil, lo abro y Android pide permiso para instalar apps de origen desconocido. Se lo doy a Chrome o al gestor de archivos y listo.

El APK va firmado siempre con la misma clave (`recursos/debug.keystore`), así que cuando compile una versión nueva se instala encima de la anterior sin perder el progreso. Esa clave es de depuración, vale para uso personal pero no para subirla a Google Play.

Si el flujo falla, en la pestaña Actions se ve el paso exacto que ha dado error.

## Si cambio las preguntas

Las preguntas están en `docs/preguntas.json`, cada una como `[enunciado, [A, B, C, D], índice de la correcta]`. Los temas son rangos de preguntas y están en `docs/index.html`, se encuentran buscando `const TEMAS`.

Después de tocar algo subo `VERSION` en `docs/sw.js` (por ejemplo `test-aux-v2`) para que la versión instalada desde Chrome se actualice, y hago push.
