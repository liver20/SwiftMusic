# 🎵 SwifTMusic · SwifTube · SwifTify

![Android](https://img.shields.io/badge/Android-8.0%2B%20(API%2026)-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.5-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203%20Expressive-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)
![Version](https://img.shields.io/badge/Version-1.0.8-00F0FF?style=for-the-badge)

**SwifTMusic** (suite **SwifTube**) es un cliente nativo de música y vídeo para **Android y Android TV** con estética **Liquid Glass** y **Material 3 Expressive**, diseñado para ofrecer reproducción Hi-Fi sin anuncios, personalización visual avanzada y tres experiencias totalmente independientes en una sola aplicación.

---

## ✨ Tres plataformas integradas e independientes

Cambia entre los tres modos con un toque o deslizando en la barra inferior. Cada modo mantiene su propia cola, historial, algoritmo y estado de reproducción:

* **🎵 SwifTMusic:** Experiencia musical completa con *Mix de canciones* en columnas de 4 filas con scroll horizontal, *Descubrimientos diarios*, *Mixes para mí*, *Rankings*, *Nuevos lanzamientos*, *Playlists destacadas para ti*, *Playlists de la comunidad*, *Álbumes para ti*, *Conciertos cerca de tu ubicación* y *Favoritos olvidados*.
* **📺 SwifTube:** Cliente de vídeo completo con recomendaciones personalizadas, Shorts, Suscripciones con indicador de novedades en tiempo real (ordenado automáticamente por últimos vídeos y limpieza del punto al visitar cada canal) y comentarios/descripción integrados.
* **💚 SwifTify:** Modo dedicado para tu cuenta de Spotify con sincronización de playlists, canciones que te gustan, artistas favoritos, lanzamientos, importación directa de enlaces `open.spotify.com` y reproducción Hi-Fi sin anuncios.

---

## 🚀 Características principales

### 🎨 Interfaz Liquid Glass & Material 3 Expressive
* **Color dinámico en tiempo real:** Extrae la paleta de colores directamente de la carátula o miniatura activa.
* **Modo Negro Puro OLED** e intensidad de cristal ajustable.
* **Píldora flotante inteligente:** Al abrir la app o cambiar de modo, restaura automáticamente la última canción/vídeo de tu playlist en la barra inferior lista para continuar. Al hacer scroll hacia abajo se compacta suavemente con controles directos de **Inicio, Play/Pausa y Búsqueda**.
* **Barra inferior personalizable:** Reordena las pestañas desde Ajustes y oculta secciones como Shorts o Descargas.
* **Animaciones fluidas:** Indicadores ondulados estilo Gmail / Material 3 Expressive para actualizaciones y *pull-to-refresh*.

### 🎧 Reproductor de Música y Vídeo de última generación
* **3 estilos visuales retro en música:** Alterna en directo entre **Vinilo con aguja animada**, **CD holográfico giratorio** y **Cassette con carretes en movimiento**.
* **Letras sincronizadas y traducción:** Letras en tiempo real (LRCLIB, Spotify Color-Lyrics y YouTube Music) con traducción instantánea a múltiples idiomas.
* **Ecualizador allEQ (10 bandas DSP):** Gráfico táctil interactivo (31 Hz – 16 kHz), presets, Pre-Amp, Dynamic Bass Boost y limitador de seguridad (-1.5 dBFS).
* **Resumen IA de vídeos (50%):** Analiza la transcripción del vídeo para mostrar puntos clave clicables y reproducir una versión condensada a la mitad de duración.
* **Idiomas, Subtítulos y Doblaje por voz IA:** Cambio de pistas de audio, subtítulos traducidos y narración por voz IA en directo.
* **Gestos y control total:**
  * Zoom continuo y fluido por pellizco (hasta 2.5x) en vídeo.
  * Giro automático por sensor + botón dedicado de rotación en el reproductor.
  * Gestos de brillo (izquierda), volumen (derecha) y doble toque (±10 s).
  * Modo **Picture-in-Picture (PiP)** y ventana flotante movible.
  * Selector unificado de **Comentarios y Descripción del creador** (con enlaces clicables destacados).
* **Colas inteligentes de 30 pistas:** Cola por defecto de 30 canciones, generador de playlists similares de 50 pistas, deslizar a la izquierda para quitar elementos y deslizar a la derecha en cualquier punto para cerrar la cola.
* **Notificación multimedia completa y Android Auto:** Controles de anterior (1 pista atrás real), play/pausa y siguiente desde la notificación, Bluetooth y Android Auto.

### 🛡️ Bloqueo de anuncios, Descargas y Búsqueda
* **SuperBlock & SponsorBlock:** Bloqueo de anuncios y salto silencioso automático de patrocinios, intros, autopromociones y secciones no musicales.
* **Búsqueda por aproximación letra a letra:** Motor *fuzzy* tolerante a errores tipográficos y acentos, con resultados en vivo al escribir e historial reciente en la parte inferior con carátula/foto según el tipo (artista, álbum o single).
* **Descargas Offline:** Guarda música (M4A/WebM) y vídeos (MP4) para reproducir sin conexión, exportar a la carpeta `Descargas/SwifTube` o compartir.
* **Votos sincronizados:** Sincronización bidireccional de *Me gusta / No me gusta* con tu cuenta de YouTube o Spotify, más soporte de *Return YouTube Dislike* y *DeArrow*.
* **Historial independiente:** Acceso rápido desde la barra superior con historial separado para vídeos de SwifTube, canciones de SwifTMusic y pistas de SwifTify.

### 🔒 Seguridad y Actualizaciones OTA
* **Cifrado en reposo:** Cookies, tokens OAuth y sesiones protegidas mediante **AES-256-GCM** respaldado por Android KeyStore y verificación de integridad **SHA-256**.
* **Actualizaciones OTA automáticas:** Comprobación y descarga automática al iniciar la app con barra de progreso ondulada y registro de novedades (*What's New*) tras cada actualización.

---

## 🛠️ Stack tecnológico

* **Lenguaje:** Kotlin + Coroutines & Flow
* **UI:** Jetpack Compose, Material 3, Compose for TV, Coil, Palette API
* **Reproducción:** AndroidX Media3 (ExoPlayer, HLS/DASH, MediaLibraryService)
* **Extracción y Red:** InnerTube API, NewPipeExtractor, OkHttp, Kotlinx Serialization
* **Persistencia y Seguridad:** Jetpack DataStore + Android KeyStore (AES-256-GCM / SHA-256)

---

## 🙏 Agradecimientos

* **[allEQ (omixin/allEQ)](https://github.com/omixin/allEQ):** Por la inspiración de su ecualizador DSP de 10 bandas, Pre-Amp, Dynamic Bass Boost y limitador de seguridad.
* **[SponsorBlock](https://sponsor.ajay.app/):** Por su bloqueador de patrocinios y segmentos impulsado por la comunidad.
* **[NewPipeExtractor](https://github.com/TeamNewPipe/NewPipeExtractor)**, **[LRCLIB](https://lrclib.net/)**, **[Return YouTube Dislike](https://returnyoutubedislike.com/)** y **[DeArrow](https://dearrow.ajay.app/)**.

---

## ⚙️ Compilación

```bash
# Clonar el repositorio
git clone <url-del-repositorio>
cd nuviotube

# Compilar APK Release
./gradlew assembleRelease
