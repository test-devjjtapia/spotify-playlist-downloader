<p align="center">
  <img src="fastlane/metadata/android/en-US/images/featureGraphic.png" alt="Logo">
</p>

<h1 align="center">Spotify Playlist Downloader</h1>

<p align="center">
  <a href="https://f-droid.org/en/packages/dev.sumanth.spd/"><img src="https://img.shields.io/f-droid/v/dev.sumanth.spd?style=for-the-badge&logo=f-droid&logoColor=white" alt="F-Droid"></a>
  <a href="https://github.com/supersu-man/spotify-playlist-downloader/releases"><img src="https://img.shields.io/github/v/release/supersu-man/spotify-playlist-downloader?style=for-the-badge&color=1DB954" alt="Release"></a>
  <img src="https://img.shields.io/github/license/supersu-man/spotify-playlist-downloader?style=for-the-badge" alt="Licencia">
  <img src="https://img.shields.io/github/stars/supersu-man/spotify-playlist-downloader?style=for-the-badge" alt="Estrellas">
</p>

<p align="center">
  <strong>Una aplicación Android intuitiva y completa que descarga playlists de Spotify directamente al almacenamiento de tu dispositivo.</strong><br>
  Obtiene los metadatos de las canciones de Spotify mediante scraping, busca streams de audio de alta calidad en YouTube Music y guarda archivos de audio con etiquetas y portadas de alta resolución.
</p>

---

## ✨ Características

- 🎵 **Scraping directo de Spotify**: Obtiene los metadatos de las playlists directamente, sin necesidad de claves de API de Spotify ni de iniciar sesión.
- 📲 **Integración con Spotify**: Recibe enlaces de playlists compartidos directamente desde la aplicación de Spotify mediante el menú para compartir de Android.
- 🎧 **Audio de YouTube Music**: Usa [NewPipe Extractor](https://github.com/TeamNewPipe/NewPipeExtractor) para encontrar los streams de YouTube Music de mayor calidad que coincidan con cada canción.
- 🏷️ **Metadatos y portadas de alta resolución integrados**: Incorpora automáticamente el título, artista, álbum y la portada de alta resolución en cada archivo de audio.
- ⚡ **Etiquetado con FFmpeg y conversión opcional a MP3**: Utiliza FFmpeg Kit para realizar remuxing de audio, etiquetar metadatos y convertir opcionalmente de M4A a MP3.
- 📂 **Storage Access Framework (SAF)**: Selecciona una carpeta personalizada en el almacenamiento de tu dispositivo para guardar las canciones descargadas.
- 🔄 **Gestión de cola y reintentos selectivos**: Consulta el progreso de descarga de cada canción en tiempo real, cancela descargas o procesos de scraping activos y reintenta fácilmente las descargas fallidas.
- 🔔 **Servicio de descarga en segundo plano**: Las descargas se ejecutan mediante un foreground service con actualizaciones de progreso en la barra de notificaciones.
- 🚀 **Actualizaciones automáticas en la aplicación**: El verificador integrado te notifica automáticamente cuando hay una nueva versión disponible en GitHub.
- 🎨 **Diseño moderno con Material 3**: Desarrollado con Jetpack Compose, con animaciones fluidas, temas claro y oscuro, y navegación sencilla.

---

## 🚀 Cómo funciona

1. **Comparte o pega el enlace**: Pega la URL de una playlist pública de Spotify o compártela directamente desde la aplicación de Spotify.
2. **Obtiene los metadatos**: La aplicación obtiene directamente los detalles de la playlist, la lista de canciones y las portadas de los álbumes.
3. **Busca el stream**: Encuentra automáticamente el stream de audio que mejor coincide en YouTube Music.
4. **Etiqueta y convierte**: Usa FFmpeg para agregar metadatos al archivo de audio y convertirlo opcionalmente a MP3.
5. **Guarda localmente**: Guarda los archivos procesados directamente en la carpeta que elegiste.

---

## 📥 Instalación

[<img src="https://fdroid.gitlab.io/artwork/badge/get-it-on.png"
    alt="Consíguelo en F-Droid"
    height="80">](https://f-droid.org/en/packages/dev.sumanth.spd/)

### F-Droid
Descarga e instala la aplicación directamente desde [**F-Droid**](https://f-droid.org/en/packages/dev.sumanth.spd/).

### GitHub Releases
1. Ve a la página de [**Releases**](https://github.com/supersu-man/spotify-playlist-downloader/releases).
2. Descarga el archivo `.apk` de la versión más reciente.
3. Instala el APK en tu dispositivo Android (asegúrate de habilitar la instalación de fuentes desconocidas en la configuración del dispositivo).
4. Abre la aplicación, elige la ubicación de descarga en **Preferences** (Preferencias) y ¡comienza a descargar!

---

## 🛠️ Tecnologías

| Componente | Tecnología / biblioteca |
| :--- | :--- |
| **Framework de UI** | [Jetpack Compose](https://developer.android.com/jetpack/compose) (Material 3) |
| **Lenguaje** | Kotlin |
| **Obtención de audio** | [NewPipe Extractor](https://github.com/TeamNewPipe/NewPipeExtractor) |
| **Procesamiento multimedia** | [FFmpeg Kit](https://github.com/ffmpegkit-maintained/ffmpeg) |
| **Cliente HTTP** | [OkHttp](https://github.com/square/okhttp) |
| **Actualizador** | [apkupdater-library](https://github.com/supersu-man/apkupdater-library) |

---

## 🤝 Contribuciones

Si tienes ideas para nuevas funciones o mejoras, o encuentras algún error, **[crea un issue](https://github.com/supersu-man/spotify-playlist-downloader/issues)** en GitHub para sugerir funciones o reportar problemas.

---

## 📜 Licencia

Este proyecto se distribuye bajo la **licencia MIT**. Consulta [LICENSE](LICENSE) para más detalles.
