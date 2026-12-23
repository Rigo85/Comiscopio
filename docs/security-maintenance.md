# Mantenimiento de dependencias y seguridad

## Controles

Usar el Node indicado en `.node-version` y el npm de `packageManager`.
`npm run audit:security` incluye desarrollo: Electron figura allí aunque su
runtime se distribuya. El pipeline de release detiene el job si npm informa
avisos moderados o superiores. Los errores de consulta tampoco se ignoran.

`Dependency security review` se ejecuta los lunes y manualmente. Audita el
lockfile y conserva el JSON aunque falle. Además reconstruye las dependencias
Linux fijadas y genera un informe Trivy del contenedor con inventario Ubuntu.
Ese informe incluye herramientas y cabeceras, por lo que requiere revisión:
su total de CVE no es el total de vulnerabilidades de Comiscopio. Los errores
del escáner fallan el job; las coincidencias nativas no bloquean automáticamente.

## Overrides temporales de 0.3.1

electron-builder 26.18.0 y algunas transitivas aún declaran versiones anteriores
a los parches. El lockfile usa estos overrides, sin degradar el empaquetador ni
desactivar la validación de peer dependencies:

| Dependencia | Alcance | Versión mínima fijada | Motivo |
| --- | --- | --- | --- |
| minimatch | Solo ramas 9 y 10; conserva las APIs antiguas de ramas 3/5 | 11.0.21 | Avisos de patrones y escape |
| plist | Árbol del empaquetador | 5.0.1 | Parser con límite de recursión corregido |
| semver | Rama 7 anterior a 7.8.6 | 7.8.6 | Corrección de consumo de CPU al interpretar rangos |
| tar | Rama 7 | 8.1.12 | Correcciones de extracción y límites |
| node-gyp | Ramas anteriores a 13 | 13.2.0 | Compatibilidad con la API de tar 8 durante la recompilación de SQLite |

plist 5 es ESM. Node 24 permite cargar ESM síncrono desde los consumidores
CommonJS; se deben comprobar también las APIs que estos consumidores usan.
No se publica macOS. El empaquetado Linux/Windows y la recompilación de SQLite
son comprobaciones necesarias de los overrides, además de una auditoría limpia.
Revisar su eliminación cuando los paquetes padres incorporen versiones corregidas.
No extender overrides de minimatch a las ramas con API de función antigua.

## Avisos de obsolescencia pendientes

`npm ci` todavía muestra avisos de dependencias transitivas de las herramientas:
`dts-resolver` llega por `@angular/build`/`rolldown-plugin-dts`; `glob` e
`inflight`, por `@electron/asar`; `boolean`, por `@electron/get`/`global-agent`;
y `rimraf` también llega por la cadena del instalador Squirrel. El proyecto
publica portables, no instaladores Squirrel.

Son avisos distintos del resultado de `npm audit`. La auditoría de 0.3.1 no
informa vulnerabilidades npm, pero eso no elimina la obsolescencia ni garantiza
que nunca aparezcan avisos nuevos. Revisar actualizaciones de los paquetes
padres y sus APIs antes de imponer otros overrides mayores solo para silenciar
la instalación. Estas herramientas no forman parte del runtime empaquetado.

Vitest también avisa de un futuro cambio del cargador de configuración de
Vite: el archivo actual combina sintaxis ESM y carga CommonJS. La configuración
funciona con las versiones fijadas; revisar ese punto al migrar a la versión
mayor que cambie el cargador, sin ocultar el aviso mediante variables de entorno.

## Lectores nativos

1. Revisar los avisos de MuPDF, libvips, libarchive, UnRAR, LZMA SDK y Debian
   unace, además de npm. Las versiones/hash de fuentes Linux están en
   `native/deps/versions.env`; UnRAR Windows se fija en `unrar.cmake`.
2. Refrescar Ubuntu invalidando la capa `APT_REFRESH` del Dockerfile. Conservar
   la base ABI glibc 2.35 salvo una decisión explícita de compatibilidad.
3. Actualizar MSYS2 como conjunto consistente. El build Windows comprueba mínimos
   de libvips 8.19.0, libarchive 3.8.11, MuPDF 1.28.7 y Brotli 1.2.1. No copiar
   DLL nuevas aisladas al paquete antiguo: puede cambiar el ABI.
4. Comprobar también las bibliotecas estáticas incluidas por MuPDF. Los parches
   de paquetes Ubuntu no modifican `libmupdf-third.a` ya compilado.
5. En ACE, preservar los límites de extracción, listado y salida, el protocolo
   del helper y los ajustes de rutas de `README.comiscopio.md`.
6. Contrastar los avisos con las bibliotecas efectivamente empaquetadas y los
   formatos/API usados. Registrar cualquier aviso pendiente y su alcance; no
   considerar seguro un componente solo porque no aparece en npm audit.

Las bibliotecas y manifiestos reales viajan en `resources/native`. Windows
consume MSYS2 actualizado, de modo que dos builds del mismo código en fechas
distintas pueden incorporar DLL diferentes. El inventario de cada build debe
conservarse junto a sus informes.

## Validación y publicación

Actualizar la versión antes de construir. Generar los metadatos desde
`package.json`; no editar «Acerca de» a mano. Probar primero Linux, después
Windows 11 y finalmente Windows 10 con los mismos binarios de Windows.
Ejecutar una ronda a la vez y usar perfiles/resultados nuevos. La compilación
portable Linux limita los workers a dos tareas por defecto; se puede ajustar
`COMISCOPIO_BUILD_JOBS` según la memoria disponible.

Repetir auditoría, compilación, pruebas de SQLite, workers y artefactos finales.
Revisar apertura y navegación por formato, miniaturas, rueda, drag/drop, cierre
y limpieza. Mantener los resultados separados de los de releases anteriores.
Las notas históricas de septiembre de 2026 describen aquella validación, no el
estado vigente de las bases de avisos.

Tras aprobar las comprobaciones locales, hacer commit/push y esperar los jobs
Linux/Windows de rama. Crear el tag correspondiente a `package.json`; el job de
release vuelve a compilar y probar, y solo publica si ambos sistemas aprueban.
Después comprobar las descargas y `SHA256SUMS.txt` del release.
