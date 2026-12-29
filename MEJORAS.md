# Propuestas de mejora

Este documento recoge mejoras recomendadas para Spotify Playlist Downloader, basadas en el código revisado. Son propuestas; no describen cambios ya implementados. El orden prioriza primero los casos en los que la aplicación podría comunicar éxito sin haber guardado correctamente el audio.

## 1. Asegurar que “completado” significa archivo guardado correctamente

**Problema observado:** En `app/src/main/java/dev/sumanth/spd/utils/Downloader.kt`, si `ContentResolver.openOutputStream()` devuelve `null`, el bloque de copia se omite y la función continúa como si hubiera terminado. Además, cuando FFmpeg falla al convertir a MP3, `convertToMp3()` devuelve el archivo de entrada; el llamador todavía puede guardarlo con extensión `.mp3`. En ambos casos, `DownloadService` puede marcar la pista como completada aunque el resultado falte o tenga formato distinto al indicado.

**Cómo implementarlo:**
- Tratar un `OutputStream` nulo como error explícito (`IOException`) y no como una copia opcional.
- Comprobar el código de salida de FFmpeg. Si la conversión solicitada falla, propagar el fallo para que la pista quede como fallida; no devolver el original como resultado MP3.
- Para el etiquetado sin conversión, definir si el fallo de FFmpeg debe impedir la descarga o permitir guardar el audio sin etiquetas. Si se permite, esa condición debe ser visible y no confundirse con un etiquetado exitoso.
- En `DownloadService`, actualizar el estado a `COMPLETE` únicamente después de confirmar que el archivo final se escribió correctamente.

**Criterio de aceptación:** una salida SAF nula o un fallo de conversión no produce estado `COMPLETE`; una conversión fallida nunca genera un archivo M4A con nombre `.mp3`.

## 2. Limpiar temporales y evitar archivos de destino incompletos

**Problema observado:** `downloadFile()` crea temporales en la caché y archivos en el directorio elegido. Los errores durante la descarga, el procesamiento o la copia pueden interrumpir el flujo antes de borrar los temporales; también pueden dejar un archivo de destino parcial. Esto ocupa espacio y puede confundir un reintento.

**Cómo implementarlo:**
- Organizar la descarga, miniatura y salida procesada con limpieza garantizada en `finally`, teniendo cuidado de no borrar el archivo antes de terminar la copia.
- Si falla la copia al destino SAF, eliminar el documento parcial que se acababa de crear y volver a propagar el error.
- Definir una política para nombres repetidos (por ejemplo, sobrescribir de forma deliberada o generar un nombre único) y aplicarla antes de iniciar la escritura.
- Mantener la cancelación como cancelación, no convertirla en un fallo genérico, y limpiar los mismos recursos también cuando se cancela.

**Criterio de aceptación:** después de éxito, error o cancelación, no quedan temporales propios de esa operación; un reintento no se encuentra con una salida parcial creada por el intento anterior.

## 3. Recuperar la cola si Android termina el proceso

**Problema observado:** `DownloadState` mantiene las pistas y su estado en memoria compartida. Si el sistema termina el proceso durante una descarga, la cola y el progreso pueden desaparecer, y una pista puede haber quedado a medio escribir.

**Cómo implementarlo:**
- Persistir los datos de la cola que se necesitan para restaurar la pantalla (metadatos de playlist y pistas, selección y estado), usando almacenamiento local estructurado apropiado para datos de cola.
- Al iniciar la app o el servicio, detectar pistas que quedaron en `DOWNLOADING` y marcarlas como interrumpidas o reintentables; no asumir que un archivo existente está completo.
- Guardar el estado en transiciones importantes, no en cada actualización de progreso de alta frecuencia.
- No persistir enlaces de stream temporales si se pueden volver a buscar; obtener un stream nuevo para reintentos y validar los archivos de salida antes de reanudarlos.
- Definir claramente qué se conserva tras “Reset” y qué pasa con una playlist parcialmente descargada.

**Criterio de aceptación:** tras cerrar el proceso durante una descarga y volver a abrir la app, la cola tiene un estado coherente, las pistas interrumpidas se pueden reintentar y ningún archivo parcial aparece como completado.

## 4. Añadir pruebas enfocadas en fallos y cancelación

**Estado observado:** el proyecto ya incluye JUnit y CI ejecuta `testGithubDebugUnitTest`, pero no se identificaron pruebas en el árbol de fuentes revisado. Las áreas de red, FFmpeg y SAF son especialmente difíciles de validar manualmente.

**Cómo implementarlo:**
- Añadir primero pruebas unitarias a la lógica que decide qué estado asignar al resultado de guardar, convertir y cancelar.
- Introducir límites sustituibles para búsqueda de streams, procesamiento de audio y escritura del archivo, para que las pruebas puedan simular éxito, errores y cancelación sin acceder a YouTube, Spotify ni almacenamiento Android real.
- Cubrir casos mínimos: FFmpeg devuelve error; no existe stream reproducible; SAF no entrega un stream de salida; copia falla a mitad; cancelación durante descarga; reintento de una pista fallida.
- Mantener la ejecución en el workflow actual y comprobar que los informes se publican también si falla el test.

**Criterio de aceptación:** cada fallo listado tiene una prueba que comprueba tanto el estado visible de la pista como la limpieza de recursos; el workflow existente sigue ejecutando estas pruebas.

## 5. Separar responsabilidades sin rediseñar toda la app

**Problema observado:** el objeto `DownloadManager` en `Downloader.kt` concentra búsqueda en YouTube, HTTP, descarga, miniaturas, FFmpeg, nombres de archivo y escritura SAF. Esa concentración dificulta aislar fallos y probar el flujo.

**Cómo implementarlo:**
- En un cambio gradual, extraer límites pequeños para (a) buscar y seleccionar el stream, (b) descargar/procesar audio y (c) escribirlo mediante SAF.
- Dejar en la capa de coordinación la secuencia y el manejo de estados; evitar mover simultáneamente la UI, el servicio y el modelo.
- Mantener los mismos resultados observables mientras se extraen responsabilidades, y añadir pruebas antes de alterar el comportamiento.

**Criterio de aceptación:** cada componente tiene una responsabilidad clara y puede probarse con dependencias simuladas; no cambia el flujo de usuario ni los formatos soportados por el mero hecho de refactorizar.

## 6. Mejorar tolerancia a servicios externos cambiantes

**Contexto:** el scraping de Spotify y la extracción/búsqueda de YouTube Music dependen de interfaces no oficiales y de respuestas de servicios remotos. Aunque la búsqueda ya prueba varias consultas y filtros, estos servicios pueden cambiar límites, formatos o estructura sin aviso.

**Cómo implementarlo:**
- Clasificar errores de red, bloqueo/rate limit, respuesta inválida y ausencia de resultados para mostrar mensajes accionables y evitar reintentos inútiles.
- Aplicar reintentos acotados solo a errores transitorios, con espera incremental y cancelable; no reintentar indefinidamente ni bloquear la cola completa por una pista.
- Mantener los tiempos de espera explícitos y registrar información técnica útil sin incluir datos sensibles ni URLs temporales en registros persistentes.
- Informar en la app y en la documentación que la disponibilidad depende de servicios externos y que el usuario debe tener derecho a descargar el contenido elegido y respetar los términos aplicables.

**Criterio de aceptación:** ante un fallo remoto la pista recibe un estado y mensaje comprensibles, la operación puede cancelarse y el resto de la cola continúa según la política definida.

## Secuencia sugerida

1. Corregir los falsos éxitos de conversión y guardado (mejora 1).
2. Asegurar limpieza, cancelación y reintentos de archivos parciales (mejora 2).
3. Añadir pruebas de esos comportamientos para evitar regresiones (mejora 4).
4. Persistir la cola y recuperar operaciones interrumpidas (mejora 3).
5. Separar las responsabilidades de descarga y robustecer la comunicación con servicios externos (mejoras 5 y 6).

Las mejoras de persistencia y refactorización conviene hacerlas en cambios separados para reducir el riesgo y facilitar la revisión.
