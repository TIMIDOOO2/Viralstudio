<div align="center">

# 🎬 ViralStudio

### Convierte tu voz en videos virales. Tú hablas; la IA hace el video.

Graba un audio de 30–90 segundos, elige un estilo y ViralStudio arma el video entero —guion, voz, escenas, música y subtítulos— listo para subir a YouTube, TikTok, Reels o Shorts.

*App de escritorio · funciona en tu ordenador · tus datos no salen de ahí*

</div>

---

![La pantalla de inicio de ViralStudio](docs/capturas/inicio.jpg)

## 🎞️ Mira cómo salen

Ejemplos hechos con la propia app. Pulsa para ver el video.

<table>
<tr>
<td align="center" width="33%"><a href="docs/videos/caricatura-3d.mp4"><img src="docs/videos/caricatura-3d.jpg" width="240"></a><br><b>Caricatura 3D</b><br><sub>Vertical · 9:16</sub></td>
<td align="center" width="33%"><a href="docs/videos/reel-alcohol.mp4"><img src="docs/videos/reel-alcohol.jpg" width="240"></a><br><b>Reel explicativo</b><br><sub>Vertical · 9:16</sub></td>
<td align="center" width="33%"><a href="docs/videos/reel-estrella-verde.mp4"><img src="docs/videos/reel-estrella-verde.jpg" width="240"></a><br><b>Reel explicativo</b><br><sub>Vertical · 9:16</sub></td>
</tr>
</table>

## ¿Qué es?

ViralStudio es una app de escritorio para crear videos virales sin editar nada a mano. Tú pones la **idea y la voz**; una **IA de código** (Claude, Gemini CLI, Codex, Cursor… la que uses) hace el trabajo pesado por detrás, en tu propio ordenador: escribe el guion, monta las escenas, pone la música y los subtítulos, y renderiza el MP4 final.

No programas, no tocas un editor de video, no peleas con plantillas. Hablas con la app y el video aparece.

## ✨ Por qué usarla

- **De tu voz a un video terminado.** Subes un audio (MP3, WAV o M4A) y recibes un video montado, con subtítulos y música.
- **10 estilos listos**, cada uno con su propio look, cámara y ritmo. Documentales, historia, finanzas, caricatura 3D, clips… (abajo están todos).
- **La maneja cualquier IA de código.** Da igual si usas Claude, Gemini CLI, Codex o Cursor: todas siguen el mismo manual ([`AGENTS.md`](AGENTS.md)).
- **Todo en tu ordenador.** La app se abre solo en local, con una llave secreta que cambia cada vez. Tus claves y tus videos no se envían a ningún sitio.
- **Para redes.** Al terminar te deja el título, la descripción y los hashtags listos para copiar en cada red.
- **Se instala con un `setup.exe`.** Doble clic y a crear. No hay que instalar Node ni nada a mano.

## 🎨 Los estilos

![Galería de estilos](docs/capturas/estilos.jpg)

| Estilo | Formato | Para qué |
|---|---|---|
| **Documentales del espacio (Orbit)** | Horizontal 16:9 | Documentales de espacio tipo «¿Qué te mataría primero en Venus?» |
| **Historia completa** | Horizontal 16:9 | Historia contada de principio a fin, con mapas y arte de época |
| **Documental de finanzas** | Horizontal 16:9 | Casos de negocios y dinero, con material real |
| **Golpes e historia oscura** | Horizontal 16:9 | Crímenes, golpes y sucesos poco contados |
| **Desastres de ingeniería** | Horizontal 16:9 | Qué falló y por qué, con diagramas |
| **Reels explicativos** | Vertical 9:16 | Explica algo en un short, con un personaje que habla |
| **Caricatura 3D** | Vertical 9:16 | Historias en caricatura 3D |
| **Historias de Roblox** | Vertical 9:16 | Historias en 3D estilo Roblox, en primera persona |
| **Clips virales (Clipper)** | Vertical 9:16 | Recorta los momentos virales de un video largo |
| **Editor de tus videos** | Vertical 9:16 | Edición básica de tu propio material |

## 🔌 Conecta tus herramientas

![Pantalla de conexiones](docs/capturas/conexiones.jpg)

- **IA de código** (Claude, Gemini CLI, Codex, Cursor…): construye los videos por detrás.
- **ElevenLabs** (opcional): voces realistas con tu propia cuenta. Si no, hay una **voz incluida** que funciona sin clave.
- **Redes** (YouTube, TikTok, Instagram, Facebook): te deja los textos y el archivo listos para subir. *La app nunca publica por su cuenta.*

Las claves se guardan **solo en tu ordenador** y no se muestran en pantalla.

## ⚙️ Cómo funciona

![Elegir un estilo para un video nuevo](docs/capturas/nuevo-video.jpg)

1. **Elige un estilo** y pulsa *Nuevo video*.
2. **Sube tu voz** (o deja que la IA proponga ideas investigando lo que está pegando ahora).
3. La IA **escucha tu voz**, arma las **escenas**, la **música** y los **subtítulos**, y te enseña el avance en vivo.
4. Apruebas, y ViralStudio **renderiza el MP4 final** y guarda el video en *Mis videos* con sus textos para redes.

Por dentro, la IA abre la app y escucha lo que haces con un bucle sencillo (`abrir` → `esperar` → hacer la acción → volver a escuchar). Todo el manual está en [`AGENTS.md`](AGENTS.md), y por eso **cualquier** asistente de código puede manejarla igual.

## 📦 Instalación

Descarga el instalador desde la sección **[Releases](../../releases)** y ejecútalo:

- **`ViralStudio-setup-completo.exe`** — trae **todo** (app + modelos + Node). No descarga nada: funciona sin internet. Es más grande.
- **`ViralStudio-setup.exe`** (ligero) — trae la app y Node; los modelos de cada estilo se descargan la primera vez que lo preparas. Es pequeño.

El instalador crea el acceso directo y deja la app lista. Ábrela y empieza.

## 🔒 Protección y privacidad

- La app **solo se abre desde tu ordenador**, con una llave secreta que cambia en cada arranque.
- La licencia va **atada a tu equipo** y el permiso llega **firmado** por el servidor: no se puede copiar a otra máquina.
- La página no carga código de otras webs ni se puede incrustar en otra.
- Tus claves, conexiones y videos **se quedan en tu ordenador**.

## 📄 Licencia

**No comercial.** Autor: **timidoo2**. Está **prohibida la venta, reventa o redistribución** de la app y su código. Los videos que creas son **tuyos**. Ver [`LICENSE-VIRALSTUDIO.txt`](LICENSE-VIRALSTUDIO.txt).

---

<div align="center">
<sub>ViralStudio © timidoo2 — hecho para crear, no para vender.</sub>
</div>
