# Plan de acción: versión de escritorio

## 1. Objetivo y alcance

Crear una aplicación de escritorio para Linux, Windows y macOS que permita consultar playlists públicas de Spotify, seleccionar pistas, buscar audio disponible en YouTube Music y guardarlo en una carpeta elegida por el usuario, con metadatos y conversión opcional a MP3.

Este documento es una **propuesta para revisión**, no una implementación ni una promesa de compatibilidad. La aplicación Android debe seguir funcionando y distribuyéndose por sus canales actuales. No se propone cambiar el repositorio hasta aprobar el diseño.

El usuario debe tener derecho a descargar el contenido elegido y cumplir los términos de los servicios y la legislación aplicable. La disponibilidad del scraping y la extracción depende de servicios externos y puede cambiar sin previo aviso; no se propone eludir controles de acceso, DRM ni restricciones de esos servicios.

### Primera versión propuesta

- Introducir una URL de playlist pública, consultar y mostrar su contenido.
- Elegir una carpeta local y seleccionar pistas individualmente o en grupo.
- Buscar, descargar y procesar pistas una por una, mostrando progreso por pista.
- Mantener el formato de audio obtenido o solicitar conversión a MP3.
- Cancelar, identificar fallos y reintentar pistas fallidas.
- Guardar preferencias y estado de cola suficiente para recuperar una sesión interrumpida.
- Ofrecer interfaz con teclado, lectores de pantalla y escalado básico.

**Fuera del primer lanzamiento:** importación por el menú de compartir de Android, integración con la bandeja del sistema, descarga en paralelo, múltiples playlists simultáneas, actualizaciones automáticas silenciosas y sincronización entre dispositivos. Las notificaciones nativas son opcionales después del lanzamiento inicial.

## 2. Punto de partida y viabilidad

El repositorio contiene una única aplicación Android en Kotlin y Compose. `MainActivity`, los `ViewModel`, `DownloadService`, `SharedPref`, SAF y el actualizador APK tienen dependencias Android. El flujo de descarga combina búsqueda, red, FFmpeg y almacenamiento en `utils/Downloader.kt`. El scraper también usa utilidades Android y `org.json`. La configuración actual incluye los sabores `github` y `fdroid`, JDK 17 para Gradle, y dependencias de OkHttp, NewPipe Extractor y FFmpeg Kit.

| Componente actual | Posible reutilización | Trabajo o límite |
|---|---|---|
| Modelos de pista y estados | Alta: son Kotlin sin `Context`. | Revisar estados persistidos y errores; evitar acoplarlos a la UI. |
| Reglas de selección y cola | Parcial. | Extraerlas de `HomeScreenViewModel` y del estado en memoria; adaptar ciclo de vida y persistencia. |
| Scraping de Spotify | Parcial. | Sustituir `android.util.Base64` y `Log`, proporcionar JSON compatible en JVM y verificar las dependencias y el funcionamiento real; sigue dependiendo de respuestas externas no oficiales. |
| Búsqueda con NewPipe y red OkHttp | Candidatas para compartir en JVM. | Validar versiones, inicialización, licencias y comportamiento en Android y escritorio antes de extraerlas. No se garantiza que una coincidencia sea la grabación deseada. |
| Pantallas Compose | Parcial. | Reutilizar componentes visuales compatibles cuando se compruebe su portabilidad; adaptar selectores Android, navegación, ventanas y gestión del estado. No asumir que toda la UI compila sin cambios. |
| `DownloadService` y notificaciones | No directamente. | Implementar un coordinador de trabajos de escritorio y definir el comportamiento al cerrar la app; el servicio en primer plano es exclusivo de Android. |
| SAF y preferencias Android | No directamente. | Usar rutas locales y un almacén de preferencias/cola por plataforma. |
| FFmpeg Kit actual | No asumir compatibilidad de escritorio. | Evaluar un ejecutable FFmpeg por sistema y arquitectura u otra integración JVM compatible; verificar empaquetado y licencias. |
| Actualizador APK | No. | Primera versión con actualización manual mediante página de descargas; una solución automática requiere diseño y aprobación posteriores. |
| Intents para compartir | No. | Primera versión con pegar URL; integración de asociaciones o protocolos de escritorio queda para después. |

El uso de Kotlin/JVM permite empezar compartiendo un módulo de lógica compatible con Android y escritorio. **No es obligatorio convertir todo el proyecto a Kotlin Multiplatform** para obtener una versión JVM de escritorio. Compose Multiplatform es la opción propuesta para la UI, pero se debe validar su combinación de versiones con el Gradle y Android Gradle Plugin existentes antes de comprometerse con ella.

## 3. Diseño técnico propuesto

### 3.1 Organización objetivo

La siguiente estructura es conceptual y se introduciría gradualmente solo después de la aprobación:

```text
app/                  Aplicación Android existente y adaptadores Android
shared/               Modelos, casos de uso y contratos sin dependencias Android
desktop/              Ventana, presentación y adaptadores de escritorio
```

Inicialmente, `shared` sería una biblioteca Kotlin/JVM consumida por `app` y `desktop`; se confirmará que sus dependencias y bytecode sean compatibles con ambos. `desktop` usaría Compose Multiplatform para abrir la ventana. Si se comprueba que compartir UI aporta valor sin forzar versiones incompatibles, se podrá extraer una capa visual compartida más adelante. No se propone migrar toda la interfaz Android de una vez.

```text
UI Android / UI escritorio
          │
          ▼
  Casos de uso y estado de cola
          │
          ├── PlaylistSource  ── obtención de metadatos
          ├── AudioSource     ── búsqueda y selección de stream
          ├── AudioProcessor  ── etiquetas y conversión
          ├── OutputStore     ── escritura final
          └── QueueStore      ── recuperación de estado
                   │
         Adaptadores por plataforma
```

Los nombres son orientativos, no una API definitiva. Extraer solo los contratos necesarios para probar los límites externos. La coordinación debe devolver errores y estados explícitos; el estado visible de Compose debe observar resultados, no ser la única copia de la cola.

### 3.2 Flujo y garantías

1. Validar la URL y cargar la playlist sin bloquear la interfaz.
2. Presentar resultados y permitir selección antes de iniciar la descarga.
3. Crear una cola persistida con las pistas, la configuración aplicable y un identificador por pista. No guardar URLs de stream temporales ni credenciales o tokens en la cola.
4. Procesar una pista a la vez: buscar candidato, descargar a un temporal propio, procesar audio y copiar o mover al destino.
5. Marcar una pista como completada **solo después de que la escritura final haya terminado correctamente**. Si falla la conversión solicitada, no guardar el formato original con extensión `.mp3`.
6. Ante fallo o cancelación, cerrar recursos, limpiar temporales y eliminar únicamente el destino parcial creado por esa operación. No borrar archivos preexistentes.
7. Al reiniciar tras una interrupción, conservar las pistas completadas, marcar las que estaban en curso como interrumpidas/reintentables y buscar de nuevo sus streams.

Los estados de referencia serían `pendiente`, `buscando`, `descargando`, `procesando`, `completada`, `fallida` e `interrumpida`. Los detalles de implementación pueden diferir, pero la interfaz debe distinguir claramente éxito, fallo y cancelación. Para evitar sobrescrituras accidentales, la propuesta inicial es **generar un nombre único** cuando el destino ya exista; el comportamiento exacto debe probarse con nombres duplicados y rutas no válidas en los tres sistemas.

### 3.3 Almacenamiento y ciclo de vida

- Seleccionar un directorio con un diálogo de escritorio y comprobar que existe y permite escritura antes de iniciar; volver a manejar errores si los permisos cambian durante la ejecución.
- Guardar preferencias y cola en el directorio de datos de usuario de cada sistema, no junto al ejecutable. Elegir el formato o biblioteca en el prototipo y prever migraciones de esquema.
- Sanitizar nombres de archivos para cada sistema, controlar colisiones y respetar los límites de rutas. No suponer que un mismo nombre es válido en todas las plataformas.
- **Propuesta de cierre:** al cerrar la ventana durante una descarga, pedir confirmación; si se confirma, cancelar de forma segura, persistir el estado y terminar. No prometer que las descargas continúen con la aplicación cerrada.
- No guardar automáticamente el audio en ubicaciones del sistema ni pedir permisos elevados.

### 3.4 FFmpeg y archivos de audio

Evaluar en el prototipo un ejecutable FFmpeg compatible por plataforma y arquitectura, invocado como proceso hijo mediante argumentos separados, sin construir comandos de shell a partir de títulos o rutas. La aplicación debe detectar y mostrar errores de ejecución y salida; al cancelar, terminar el proceso asociado y limpiar sus temporales.

Antes de elegir una distribución de FFmpeg, verificar la disponibilidad y procedencia de binarios, arquitecturas, opciones de compilación y licencias de FFmpeg y sus códecs, incluido el codificador necesario para MP3. Determinar si se puede incluir el binario en cada instalador y qué avisos, fuentes u obligaciones corresponden. Si no está disponible un procesador válido, deshabilitar la función afectada o mostrar un error claro; no informar éxito ni alterar extensiones para ocultar el fallo.

La implementación actual escribe título y artista y puede incorporar la carátula; el README menciona también álbum. El modelo `Track` actual no contiene un campo de álbum. **No asumir paridad de metadatos de álbum**: verificar qué datos entrega el scraper y definir el comportamiento en el prototipo. Asimismo, mostrar el formato real del archivo resultante.

## 4. Diseño de interfaz propuesto

### Ventana principal

Una sola ventana, redimensionable, con un ancho inicial aproximado de 1000 px y diseño adaptable a tamaños menores. La disposición es orientativa:

```text
+-------------------------------------------------------------------+
| Spotify Playlist Downloader                         Configuración |
|-------------------------------------------------------------------|
| URL de playlist [ https://open.spotify.com/playlist/... ] [Cargar] |
| Carpeta        [ /home/usuario/Música                 ] [Elegir…]  |
|-------------------------------------------------------------------|
| Playlist: Nombre                         12 pistas seleccionadas  |
| [Seleccionar todas] [Ninguna] [Solo fallidas]     [Buscar pista…]  |
|                                                                   |
| [x] Título                         Artista             Estado      |
| [x] Canción A                      Artista A           Completada  |
| [x] Canción B                      Artista B           Descargando |
| [ ] Canción C                      Artista C           Pendiente   |
|                                                                   |
| Progreso: 1 de 2 pistas seleccionadas               [Cancelar]   |
| [ ] Convertir a MP3                         [Descargar selección] |
| Errores: 1                                [Reintentar fallidas]   |
+-------------------------------------------------------------------+
```

- **Inicio:** URL y selección de carpeta visibles; el botón de descarga permanece deshabilitado hasta que exista una playlist, una selección y un destino válido. Explicar el motivo al usuario.
- **Carga:** indicador de actividad, progreso disponible y acción para cancelar. Diferenciar URL inválida, playlist inaccesible y fallo de red.
- **Cola:** título, artista y estado por pista; el progreso global cuenta pistas y no representa porcentaje de bytes si este no se conoce. Los errores deben poder consultarse sin depender únicamente de un color.
- **Resultado:** mostrar cuántas pistas terminaron, fallaron o fueron interrumpidas; ofrecer reintento selectivo y acceso a la carpeta de destino.
- **Configuración:** carpeta predeterminada, subcarpeta por playlist, formato y enlace a información de versión/licencias. Dejar las actualizaciones automáticas fuera del alcance inicial.
- **Accesibilidad:** etiquetas para controles, foco visible, navegación completa por teclado, mensajes de estado accesibles, contraste y escalado de texto. En ventanas estrechas, reorganizar controles y permitir desplazamiento sin ocultar acciones esenciales.

Esta maqueta es un punto de partida para revisión, no una réplica exacta de Android. La apariencia final y las acciones secundarias se validarán mediante un prototipo navegable.

## 5. Plataformas y distribución

| Plataforma | Objetivo inicial para validar | Entrega propuesta | Particularidades |
|---|---|---|---|
| Windows | x86_64; otras arquitecturas sujetas a validación. | Instalador o paquete ejecutable apropiado. | Probar rutas, permisos, antivirus y firma; validar la herramienta de empaquetado en Windows. |
| macOS | Apple Silicon y/o Intel según disponibilidad de runners y dependencias. | Aplicación empaquetada e instalador/imagen. | Verificar binarios por arquitectura, firma y notarización para distribución fuera de la tienda; sin ellas puede haber advertencias o bloqueo. |
| Linux | x86_64 inicialmente; ARM64 sujeto a validación. | Paquete nativo o distribución autocontenida según la distribución elegida. | Probar dependencias gráficas, permisos, gestor de archivos y compatibilidad real con distribuciones objetivo. |

Usar las herramientas de distribución de Compose y `jpackage` como punto de partida, con una ejecución de empaquetado en cada sistema objetivo. Incluir o generar un runtime Java adecuado y verificar tamaño, licencias y dependencias nativas; no exigir Java instalado al usuario salvo que se decida expresamente. Los formatos finales y las arquitecturas **se confirmarán en la prueba de concepto**, no se dan por soportados por esta tabla.

Las versiones exactas de Kotlin, Compose, JDK, Gradle, AGP, NewPipe y FFmpeg se elegirán como conjunto compatible después de comprobar documentación y compilación real. La documentación de referencia incluye [distribución de Compose para escritorio](https://www.jetbrains.com/help/kotlin-multiplatform-dev/compose-native-distribution.html) y [jpackage](https://docs.oracle.com/en/java/javase/17/jpackage/); verificar requisitos actuales antes de fijar la matriz.

## 6. Fases de ejecución

Cada fase termina con una revisión; no iniciar la publicación general si no se cumplen los criterios anteriores.

### Fase 0 — Decisiones y prueba de viabilidad

**Trabajo:** acordar plataformas y arquitecturas prioritarias, comportamiento de cierre, política de archivos existentes y alcance de metadatos. Crear una prueba aislada con la configuración Gradle existente que abra una ventana Compose, use una biblioteca Kotlin/JVM desde Android y escritorio, y pruebe las dependencias de red/extracción y el procesamiento de un archivo de prueba propio con FFmpeg.

**Entregables:** matriz de versiones y licencias, resultados por sistema y arquitectura, prototipo mínimo y lista de incompatibilidades.

**Criterio de salida:** Android sigue compilando en sus variantes existentes y al menos el sistema prioritario ejecuta la prueba completa. Los demás sistemas requieren validación propia antes de declararse compatibles. Si no encajan las versiones, evaluar otra combinación o una UI separada sin forzar una migración total.

### Fase 1 — Confiabilidad del flujo actual

**Trabajo:** aplicar primero las mejoras de falsos éxitos, limpieza y cancelación de `MEJORAS.md`; incorporar pruebas enfocadas. Definir los contratos de resultado, colisiones y errores compartidos.

**Criterio de salida:** fallo de FFmpeg o de escritura no se marca como éxito; cancelación y errores limpian recursos sin borrar archivos preexistentes. Android conserva el comportamiento deseado y sus variantes siguen compilando.

### Fase 2 — Extraer lógica compartible

**Trabajo:** introducir el módulo compartido de forma incremental; mover modelos y casos de uso, abstraer red, procesamiento, destino y persistencia donde sea necesario. Mantener adaptadores Android y pruebas para el comportamiento existente. Sustituir las llamadas Android del scraper por alternativas compatibles donde proceda, sin alterar su lógica de negocio.

**Criterio de salida:** pruebas de los casos de uso sin Android ni red real; recorrido Android existente conservado. No mover componentes visuales solo por compartir código.

### Fase 3 — Adaptadores de escritorio

**Trabajo:** implementar selección y escritura de carpeta local, preferencias, cola persistida, procesamiento FFmpeg y control de procesos. Integrar búsqueda, descarga, cancelación y recuperación de interrupciones.

**Criterio de salida:** el flujo completo funciona con datos de prueba controlados, incluyendo fallo de red, destino no escribible, conversión fallida, cancelación y reinicio; no se marcan archivos incompletos como terminados.

### Fase 4 — Interfaz y accesibilidad

**Trabajo:** construir la ventana propuesta, estados y mensajes, selección, filtros y reintentos; añadir navegación por teclado y escalado. Reutilizar componentes Compose existentes únicamente si compilan y funcionan en ambos entornos.

**Criterio de salida:** una persona puede completar el flujo solo con teclado y entender errores, progreso y estado de cada pista. Revisar la maqueta y el prototipo con quien apruebe el producto.

### Fase 5 — Validación multiplataforma

**Trabajo:** ejecutar pruebas automatizadas y pruebas manuales en los sistemas y arquitecturas comprometidos. Probar instalaciones limpias, rutas con espacios y caracteres no ASCII, nombres duplicados, carpeta sin permisos, red interrumpida, cancelación durante FFmpeg y cierre inesperado.

**Criterio de salida:** matriz de resultados documentada; no declarar soporte para una plataforma no probada. Los fallos bloqueantes de integridad de archivos, recuperación o instalación deben quedar resueltos.

### Fase 6 — Distribución y publicación

**Trabajo:** crear CI por sistema para compilar y probar; generar artefactos, inventariar dependencias y avisos, revisar licencias y verificar instalación/desinstalación. Configurar firma y notarización donde corresponda sin incluir credenciales en el repositorio. Documentar descarga, requisitos, ubicación de datos y limitaciones.

**Criterio de salida:** un usuario puede instalar, ejecutar y desinstalar cada paquete soportado; los artefactos corresponden al código y versión publicados. Mantener intactos el flujo de release Android y sus sabores.

## 7. Plan de pruebas

| Nivel | Casos mínimos | Entorno |
|---|---|---|
| Unitarias | Selección, transiciones de estado, nombres duplicados, errores de conversión/escritura, cancelación y restauración de cola. | Dependencias simuladas; sin servicios externos. |
| Integración local | Procesar un archivo de prueba con FFmpeg, copia al destino, salida parcial, permisos y limpieza. | Archivos temporales y ejecutable controlado por la prueba. |
| Interfaz | Estados de carga/error, acciones habilitadas, selección, teclado y cierre con trabajo activo. | Automatización donde sea viable y revisión manual de accesibilidad. |
| Plataforma | Instalación, primera ejecución, rutas con espacios/Unicode, configuración persistente y desinstalación. | Windows, macOS y Linux comprometidos, por arquitectura. |
| Servicios externos | Playlist pública de prueba y resultado de búsqueda, sin depender de ello para que pasen todas las pruebas. | Prueba manual o controlada; registrar que puede fallar por cambios externos. |
| Regresión Android | Compilación y pruebas de las variantes `github` y `fdroid`; scraping, selección y descarga en dispositivo/emulador. | CI y comprobación manual cuando corresponda. |

No usar canciones ni datos privados como fixtures. Preferir audio sintético o con licencia apropiada y respuestas de red ficticias.

## 8. Riesgos y decisiones pendientes

| Riesgo o decisión | Tratamiento propuesto |
|---|---|
| Cambios o restricciones en Spotify/YouTube | Mensajes claros, errores diferenciados y pruebas con datos ficticios; no garantizar disponibilidad ni eludir restricciones. |
| Resultado de búsqueda incorrecto | Mostrar metadatos y, si el extractor lo permite, información del candidato; estudiar validación de coincidencia antes de automatizar más. No prometer coincidencia exacta. |
| Versiones Android/Compose incompatibles | Resolver en fase 0; mantener interfaces separadas si compartir UI exige cambios arriesgados. |
| Licencias y códecs FFmpeg | Revisar distribución y obligaciones por binario antes de publicar; bloquear publicación si no se resuelven. |
| Firmas y acceso a runners macOS | Confirmar recursos y certificados antes de comprometer soporte o fechas. |
| Instalador Linux universal | Elegir distribuciones y formatos concretos después de probar; no asumir que un paquete sirve para todas. |
| Estado tras interrupción | Guardar transiciones duraderas y hacer reintentable la pista interrumpida; no recuperar URLs de stream caducadas. |
| Tiempo y capacidad | Estimar tras el prototipo por plataforma; el alcance actual no permite una fecha fiable. |

### Decisiones para aprobar antes de implementar

1. ¿Qué sistema y arquitectura serán los primeros en recibir soporte?
2. ¿Se acepta cerrar/cancelar la cola al cerrar la ventana, con recuperación posterior?
3. ¿Se acepta crear nombres únicos cuando ya existe un archivo?
4. ¿Qué datos de metadatos son obligatorios para considerar el primer lanzamiento listo?
5. ¿Se distribuirán binarios FFmpeg incluidos, si las licencias y la procedencia lo permiten, o se requerirá una instalación separada?
6. ¿Qué formatos de paquete y mecanismos de firma se consideran necesarios para el lanzamiento?

## 9. Resultado esperado

Tras aprobar el plan y completar las fases, habrá una aplicación de escritorio distribuible en las plataformas efectivamente probadas, con lógica compartida donde aporte valor y adaptadores propios por sistema. Android conservará sus canales y funcionalidades; la paridad completa no se dará por supuesta y se documentará cualquier diferencia.
