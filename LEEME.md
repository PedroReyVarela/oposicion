# Apps de test para oposiciones del SCS

Aquí hay dos apps de preguntas tipo test, las dos con perfiles para Pedro y Diana y el progreso de cada uno por separado:

- **Auxiliar Administrativo**, en la carpeta `docs`: 300 preguntas del listado definitivo de la estabilización 2022, en 19 temas.
- **Celador/a**, en la carpeta `docs/celador`: 300 preguntas del listado definitivo de la estabilización 2022, en 14 temas.

En el iPhone o desde Chrome se instalan desde `https://pedroreyvarela.github.io/oposicion/` (auxiliar) y `https://pedroreyvarela.github.io/oposicion/celador/` (celador). Los APK salen en Releases como `test-aux-adm.apk` y `test-celador.apk`.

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

Con el mismo `git push` se lanza solo el flujo `.github/workflows/apk.yml`, que compila el APK en los servidores de GitHub. Tarda unos 5 minutos. Cuando acaba, los dos APK están en la pestaña Releases del repo (release "ultima").

Lo descargo desde el móvil, lo abro y Android pide permiso para instalar apps de origen desconocido. Se lo doy a Chrome o al gestor de archivos y listo.

El APK va firmado siempre con la misma clave (`recursos/debug.keystore`), así que cuando compile una versión nueva se instala encima de la anterior sin perder el progreso. Esa clave es de depuración, vale para uso personal pero no para subirla a Google Play.

Si el flujo falla, en la pestaña Actions se ve el paso exacto que ha dado error.

## Si cambio las preguntas

Las preguntas están en `docs/preguntas.json` (y en `docs/celador/preguntas.json` las de celador), cada una como `[enunciado, [A, B, C, D], índice de la correcta]`. Los temas son rangos de preguntas y están en el `index.html` de cada app, se encuentran buscando `const TEMAS`.

Después de tocar algo subo `VERSION` en el `sw.js` de esa app (por ejemplo de `v3` a `v4`) para que la versión instalada desde Chrome se actualice, y hago push.
