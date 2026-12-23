# Validación de Comiscopio 0.3.1

Validación y publicación completadas el 23 de diciembre de 2026: Linux,
Windows 11 y Windows 10 aprobados localmente; jobs Linux/Windows de rama y
tag aprobados en GitHub Actions. Las cuatro descargas publicadas coinciden
con `SHA256SUMS.txt`.

Las pruebas se ejecutaron secuencialmente: Linux, Windows 11 y Windows 10. Las
dos versiones Windows recibieron el mismo EXE/ZIP y verificaron sus hashes.
Se usaron perfiles temporales y carpetas de informes distintas de 0.3.0.

## Cambios que se validan

- Angular 22.3.4 y herramientas 22.3.2; Electron 44.13.3; SQLite mediante
  better-sqlite3 13.2.0; Node 24.24.0 y npm 11.21.3.
- Actualización de transitivas con overrides documentados en
  [mantenimiento de seguridad](security-maintenance.md).
- MuPDF 1.28.7, libvips 8.19.0, libarchive 3.8.11, UnRAR 7.3.3, LZMA SDK
  26.06 y parches Debian unace-nonfree 2.5-12, con límites propios conservados.
- Refresco de paquetes Ubuntu y MSYS2; comprobación de las dependencias reales
  de los artefactos y de «Acerca de» contra package.json.

## Evidencia local

Los reportes se conservan bajo `test-results/` y no se añaden a Git. Los datos
operativos de las VM permanecen fuera del repositorio. La auditoría inicial
del 22/12/2026 está en `test-results/security-2026-12-22/`.

La instalación limpia con `npm ci` terminó correctamente, reconstruyó
better-sqlite3 para Electron 44.13.3 y reportó cero vulnerabilidades npm.
La compilación nativa Linux pasó 3/3 pruebas CTest y no dejó dependencias
dinámicas ausentes ni inesperadas. La aplicación compiló; pasaron 105/105
pruebas unitarias, 3/3 de SQLite, 35/35 de lectores portables y las
comprobaciones adicionales de archivos (91) y documentos (13).
El paquete Linux, el tar.gz extraído y el AppImage pasaron las dos pruebas
de interfaz cada uno: formatos, límites ACE, navegación, miniaturas, progreso,
ventana existente y versión. Una auditoría npm final incluyendo desarrollo
volvió a reportar cero alertas. Esta primera ronda precede a la corrección
de apertura inicial descrita más abajo.
No se afirma ausencia de vulnerabilidades nativas a partir del resultado npm.

En Windows 11, la instalación limpia y la auditoría npm también terminaron
sin alertas. La actualización de UnRAR exigió añadir `bcrypt` al enlace Windows;
el primer fallo se conserva en los informes. Tras corregirlo pasaron 3/3 pruebas
CTest, la compilación Angular/Electron, 100 pruebas unitarias (cinco exclusivas
de Linux omitidas), 3/3 de SQLite y 23 de lectores (doce específicas de Linux
omitidas). El ajuste de enlace se incluye únicamente bajo `WIN32` y no altera
el build Linux ya probado.

La primera ronda de artefactos Windows aprobó lectores, interfaz y procesos del
ZIP, pero el EXE no mostró la primera imagen de ACE dentro del plazo. Una
repetición aislada pasó; el argumento del archivo sí llegaba al proceso. Se
identificó la entrega inicial por temporizadores como una condición de carrera
y se reemplazó por una confirmación explícita del visor, con entrega única por
ventana. Se añadió una prueba que retrasa esa confirmación cuatro segundos.
Los paquetes anteriores a esta corrección no son candidatos de publicación;
los resultados de la reconstrucción se conservan por separado. Linux volvió
a compilar y pasó 105/105 pruebas unitarias y 3/3 de interfaz tanto en el paquete
como en el tar.gz y el AppImage. Windows 11 también aprobó la ronda corregida:
100 pruebas unitarias, 3 de SQLite, 23 de lectores, 3 de interfaz del paquete,
y en el ZIP 23 de lectores, 3 de interfaz y 2 de procesos bloqueados. El EXE
abrió ACE, verificó 0.3.1, navegó y limpió los temporales al cerrar. La primera
imagen tardó 68,6 segundos desde el lanzamiento, incluida la autoextracción;
los plazos de la prueba se mantuvieron. La corrección evita perder la
apertura, pero no elimina la lentitud de arranque observada en la VM.
Windows 10 recibió esos mismos EXE/ZIP, comprobados por SHA-256. Dos rondas
con la configuración temporal de 4 GiB aprobaron lectores, pero fallaron por
plazo de primera imagen en pruebas de interfaz diferentes: navegación en la
primera y apertura por argumentos en la segunda. No se consideran una ronda
aprobada por combinar sus resultados parciales. Se conservaron ambos informes
y se añadieron capturas/estado del visor al diagnóstico, sin cambiar plazos.

La ronda completa con la configuración base restaurada de 6 GiB aprobó:
23 pruebas de lectores (12 específicas de Linux omitidas), 3 de interfaz,
2 de procesos bloqueados y el EXE portable. Este último abrió ACE, mostró
0.3.1, navegó y eliminó sus temporales al cerrar. La primera imagen tardó
48,7 segundos desde el lanzamiento, incluida la autoextracción. No se ampliaron
los plazos ni se cambiaron los binarios entre las rondas Windows 10. Windows
11 permaneció apagado durante ellas.

El host mostró actividad de disco elevada y la VM tenía memoria libre tras
un fallo: el resultado posterior no prueba que la RAM fuera la causa ni que
el arranque lento esté resuelto. Los fallos y los datos de recursos se conservan.
Evidencia Windows 10: `test-results/0.3.1-windows10/`, con la ronda aprobada
separada en `windows10-validation-6g/`. Las capturas diagnósticas añadidas durante
estas rondas no modifican las aserciones ni el código empaquetado.
Evidencia adicional Linux: `test-results/0.3.1-linux-ready/`; paquetes corregidos
en `release/0.3.1-ready-linux/`.
Evidencia Windows 11: `test-results/0.3.1-windows11/windows11-validation-ready/`;
paquetes corregidos en `release/0.3.1-ready-windows/`.

## Revisión nativa Linux

Trivy 0.77.0, con el inventario de 68 paquetes propietarios de bibliotecas
distribuidas contrastado tras aplicar el RPATH del empaquetado, reportó 304
coincidencias: 279 medias y 25 bajas, ninguna alta/crítica y ninguna con
versión corregida indicada. Antes eran 374, incluidas dos altas y 70 con
corrección disponible. Son avisos de paquetes, no pruebas de impacto alcanzable.
ImageMagick concentra 226 coincidencias; no se distribuyen todas sus herramientas
ni coders. El detalle queda en `test-results/0.3.1-linux/security/`.

Brotli dinámico quedó en `1.0.9-2ubuntu0.1`; la copia estática de MuPDF 1.28.7
usa Brotli 1.2.1. Las fuentes propias de libvips/libarchive/MuPDF/UnRAR/SDK/ACE
se revisan por separado: no quedan cubiertas por el inventario Ubuntu de Trivy.

## Primera comprobación en GitHub Actions

La [ejecución de rama](https://github.com/Rigo85/Comiscopio/actions/runs/51258305450)
aprobó Linux completo. Windows aprobó compilación, CTest, pruebas unitarias,
SQLite, lectores y la aplicación empaquetada, pero falló al extraer el ZIP.
El log de extracción mostró que Windows PowerShell 5.1 había cargado
`Microsoft.PowerShell.Archive` desde PowerShell 7 por el `PSModulePath` heredado
del runner. La llamada .NET `ExtractToDirectory` resultó incompatible; PowerShell
aun así devolvió salida 0, y la comprobación posterior detectó la ausencia del EXE.

El controlador ahora limita `PSModulePath` a los módulos de Windows PowerShell
y establece `ErrorActionPreference=Stop` al extraer. Este cambio afecta al test,
no a los binarios de Comiscopio. El primer fallo se conserva en
`test-results/0.3.1-publication/branch-windows/`.

Antes de subir la corrección se verificó en Windows 10 con un módulo de
`Expand-Archive` incompatible introducido deliberadamente en la ruta heredada.
La invocación sin aislamiento falló con la marca esperada; el controlador
corregido aprobó después la ronda completa: extracción, 23 lectores, 3 pruebas
de interfaz, 2 de procesos y el portable. Este mostró la primera imagen en
49,0 segundos, incluida la autoextracción. Los paquetes conservaron los hashes
de Windows 11. Evidencia: `test-results/0.3.1-windows10/windows10-validation-ci-env/`.

## Publicación verificada

- Commit del release: `83ec7e69465a0700d1c468e4906c859f16446c76`.
- [CI de rama corregida](https://github.com/Rigo85/Comiscopio/actions/runs/51262596780): Linux y Windows aprobados.
- [CI del tag v0.3.1](https://github.com/Rigo85/Comiscopio/actions/runs/51264550715): Linux, Windows y publicación aprobados.
- [Release v0.3.1](https://github.com/Rigo85/Comiscopio/releases/tag/v0.3.1): AppImage, tar.gz, EXE portable, ZIP y manifiesto SHA-256.

El pipeline construyó los paquetes publicados desde el tag y los probó antes
de subirlos. Se descargaron los cuatro desde el release y `sha256sum --check
--strict SHA256SUMS.txt` aprobó todas las sumas. Los informes de rama y tag
quedan en `test-results/0.3.1-publication/`; las descargas verificadas, en
`release/0.3.1-published/`, ambas rutas ignoradas por Git. Dependabot devolvió
cero alertas abiertas tras procesar el lockfile actualizado; el aviso mostrado
durante el primer push correspondía al estado anterior. Esto no cambia las
limitaciones de cobertura nativa descritas arriba.

Las dos VM terminaron apagadas limpiamente, con salida 0. La guía operativa
local fuera del repositorio se actualizó con los controladores y esta evidencia.
