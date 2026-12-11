# Lienzo — portapapeles con línea de tiempo

Reemplazo del portapapeles de Windows: todo lo que copias (texto e imágenes) cae en un lienzo organizado por hora, día, mes y año.

## Usarlo

Cada versión se publica en [Releases](https://github.com/dmore107/lienzo/releases/latest) de dos formas, con las mismas funciones:

| | Instalable | Portable |
|---|---|---|
| Archivo | `Lienzo_x.y.z_x64-setup.exe` | `Lienzo_x.y.z_portable.zip` |
| Cómo se usa | Se instala en tu perfil (sin permisos de administrador) | Se descomprime donde quieras (Documentos, una USB…) y se abre `Lienzo.exe` |
| Dónde guarda | `%LOCALAPPDATA%\com.dani.lienzo\` | En la carpeta `datos` junto a `Lienzo.exe` |
| Registro de Windows | Solo si activas Iniciar con Windows | Nunca |
| Actualizaciones | Automáticas | Automáticas: descarga el nuevo `Lienzo.exe`, verifica la firma y lo reemplaza |

Lienzo es portable cuando encuentra una carpeta `datos` junto a su ejecutable. Si la borras, se comporta como la versión instalada. Para pasar tus datos de una a otra, copia el contenido de una carpeta de datos a la otra con Lienzo cerrado.

1. Instala o descomprime Lienzo y ábrelo.
2. Queda en la bandeja del sistema (junto al reloj).
3. Ábrelo con **Alt+V** (o **Win+V** si desactivas el historial del portapapeles de Windows).
4. Copia cualquier cosa con Ctrl+C: aparece en el lienzo automáticamente.

| Acción | Cómo |
|---|---|
| Pegar en la app donde estabas | Botón ⤓ en la tarjeta, clic en un fijado, o Enter en la búsqueda |
| Buscar | Ctrl+K o empieza a escribir |
| Editar / corregir redacción | Doble clic en la tarjeta |
| Fijar | Arrastra la tarjeta al panel Fijados |
| Reordenar fijados | Arrastra un fijado arriba o abajo dentro del panel |
| Menú de opciones | Clic derecho sobre una nota, un fijado o el tablero |
| Ordenar el tablero | Clic derecho → Hora ↑/↓, A → Z, Z → A o Modo libre (también con el botón junto al conteo) |
| Modo libre | Arrastra cualquier nota a donde quieras; queda guardada en ese lugar |
| Tono de una nota | Clic derecho → Tono (gris, grafito, azul, verde, ámbar, rosa, lila) |
| Eliminar | Papelera (se vacía sola a los 30 días) |
| Zoom de la línea de tiempo | Rueda del mouse sobre ella |
| Ocultar | Esc o clic fuera (usa la chincheta de arriba para mantenerla abierta) |
| Pausar captura | Botón ‖ arriba o desde la bandeja |
| Opacidad | Botón ◐ arriba (30 % a 100 %) |
| Vista compacta | Botón de encoger arriba, o haz la ventana angosta: muestra la hora actual con lo que vas copiando |
| Moverse entre horas (compacta) | Barra izquierda: pasa el mouse para ver las horas anteriores con cuántas copias tiene cada una, y clic para ir a esa hora |
| Fijados (compacta) | Siempre visibles en la barra derecha; al pasar el mouse se abre con el texto completo, sin tapar el tablero |
| Volver a la vista completa | Botón de agrandar en la vista compacta |
| Colores de Windows | Tercer círculo de temas: usa el color de acento configurado en Windows |
| App de origen | Cada tarjeta muestra de qué programa se copió; también puedes buscar por él («chrome», «excel»…) |
| Sin duplicados | Si copias algo que ya estaba, sube al presente en lugar de repetirse |
| Iniciar con Windows | Bandeja → **Iniciar con Windows** (arranca oculto en la bandeja) |
| Actualizar | Cuando hay versión nueva aparece **Actualizar a x.y.z** arriba; también Bandeja → **Buscar actualizaciones** |

## Reuniones y capacitaciones

| Acción | Cómo |
|---|---|
| Grabar | Ícono del micrófono arriba: eliges Reunión o Capacitación y un título opcional. Siempre graba tu micrófono y el audio del PC |
| Grabar al instante | **Alt+Shift+R** o Bandeja → **Grabar reunión** (micrófono + audio del PC). El mismo atajo detiene |
| Pausar / detener | Barra roja sobre el tablero, con el tiempo y el nivel de cada fuente |
| Silenciar tu micrófono | Clic en el ícono del micrófono de la barra roja: solo se graba el audio del PC hasta que lo vuelvas a activar |
| Transcribir | Automático al terminar de grabar (o **Transcribir** en la tarjeta). Todo se procesa en tu equipo |
| Leer y escuchar | Doble clic en la tarjeta: transcripción con el audio; clic en una hora para escuchar ese momento |
| Copiar la transcripción | En el visor, botón de copiar |
| Acta | En el visor, pestaña **Acta** → **Generar acta**. Reunión: resumen, decisiones, tareas con responsable y temas con su minuto. Capacitación: conceptos, pasos y temas |
| Exportar | En el visor, botón de exportar → Word o Markdown (acta + transcripción), en `Documentos\Lienzo` |
| Modelo e idioma | Clic derecho en el tablero → **Ajustes de transcripción** (Rápido 57 MB · Equilibrado 181 MB · Preciso 547 MB) |
| Ver el audio | Clic derecho en la tarjeta → **Abrir la carpeta del audio** |

Se graban por separado tu micrófono (canal izquierdo) y lo que suena en el PC (canal derecho: Teams, Zoom, Meet, videos), en un WAV de 16 kHz (unos 230 MB por hora). Si Lienzo se cierra a mitad de una grabación, el audio se conserva hasta los últimos segundos. La transcripción marca qué dijiste **tú** y qué dijeron los **participantes** según el canal, y queda también en `transcripcion.txt` junto al audio. El modelo se descarga una sola vez desde Hugging Face y se verifica su huella SHA-256.

Avisa a los participantes que estás grabando. Si el micrófono no se oye, revisa en Configuración → Privacidad y seguridad → Micrófono que **las aplicaciones de escritorio** tengan acceso.

El acta usa Google Gemini con tu propia clave (gratis en aistudio.google.com/apikey; se pega en **Ajustes de transcripción** y queda en el Administrador de credenciales de Windows). Solo se envía el texto de la transcripción, nunca el audio, y solo cuando pulsas **Generar acta**. Con la clave gratuita Google puede usar ese texto para mejorar sus productos: evítalo en reuniones confidenciales.

## Bitácora

Para saber qué hiciste y encontrar un error: registra tus clics en las apps que elijas, con una captura de esa ventana, el nombre de lo que tocaste y el texto que se veía (OCR de Windows, sin internet).

| Acción | Cómo |
|---|---|
| Configurar | Ícono del reloj arriba → ajustes: eliges las apps, opcionalmente un texto que deba tener el título de la ventana (p. ej. el nombre de una web) y cuántos días guardar (7, 15 o 30) |
| Activar / pausar | **Alt+Shift+B**, el botón ▶/‖ de la bitácora o Bandeja → **Bitácora**. Con la bitácora activa, el reloj muestra un punto rojo |
| Revisar un día | Ícono del reloj: clics agrupados por app y ventana; clic en una captura para verla en grande con el punto donde hiciste clic (← → para avanzar) |
| Informe del día | Botón **Informe del día**: Gemini resume tu jornada y señala acciones para revisar (eliminaciones, envíos, errores en pantalla). Clic en una hora para ver esa captura |
| Tutorial | Botón **Tutorial** en un grupo de clics → Word paso a paso con las capturas, tal cual o redactado por Gemini |
| Borrar | **Borrar este día**; además se borra sola pasado el plazo elegido |

No registra lo que escribes, no captura campos de contraseña ni gestores de contraseñas, y no captura a Lienzo. Al informe y al tutorial redactado solo va texto, nunca las capturas, y solo cuando lo pides.

## Dónde quedan los datos

Solo en el equipo donde lo ejecutas:
`%LOCALAPPDATA%\com.dani.lienzo\` (base `lienzo.db`, carpeta `img`, carpeta `sesiones` con el audio de cada grabación y carpeta `bitacora` con las capturas).
Si instalas Lienzo en otro equipo, arranca vacío. Lienzo consulta en internet si hay una versión nueva en GitHub, descarga los modelos de transcripción y, solo cuando lo pides, envía texto a Gemini para el acta, el informe del día o un tutorial redactado.

El contenido que los gestores de contraseñas marcan como privado (KeePass, 1Password, Bitwarden…) no se guarda.

## Usar Win+V

Windows reserva Win+V para su propio historial. Para que Lienzo lo use:
Configuración → Sistema → Portapapeles → desactiva **Historial del portapapeles** y reinicia Lienzo (Salir desde la bandeja y abrir de nuevo). Alt+V funciona siempre.

## Desarrollo

Requiere Rust, las herramientas de compilación de Visual Studio, CMake y Node.js. Para que whisper.cpp funcione en cualquier CPU con AVX2, define antes `GGML_NATIVE=OFF` (lo hace GitHub Actions):

```
npm install
npm run dev      # abre Lienzo en modo desarrollo
npm run build    # genera el instalador en src-tauri/target/release/bundle/nsis
```

- `ui/index.html`, `ui/app.css`, `ui/app.js` — interfaz (HTML/CSS/JS, sin frameworks)
- `src-tauri/src/main.rs` — captura del portapapeles, comandos, bandeja y arranque
- `src-tauri/src/db.rs` — SQLite y migraciones numeradas (`PRAGMA user_version`)
- `src-tauri/src/win.rs` — API de Windows: portapapeles, foco, pegado, app de origen
- `src-tauri/src/rec.rs` — grabación de reuniones y capacitaciones (micrófono + audio del PC)
- `src-tauri/src/transcribe.rs` — transcripción local con whisper.cpp, modelos y cola de trabajo
- `src-tauri/src/acta.rs` — acta con Gemini y la clave en el Administrador de credenciales
- `src-tauri/src/export.rs` — exportar a Word y Markdown
- `src-tauri/src/bitacora.rs` — bitácora: clics, capturas, UI Automation y OCR de Windows
- `src-tauri/src/informe.rs` — informe del día y tutoriales en Word
- `src-tauri/src/updater.rs` — actualizaciones firmadas desde GitHub Releases

## Publicar una versión

1. Sube el número de versión en `src-tauri/tauri.conf.json`, `src-tauri/Cargo.toml` y `package.json` (por ejemplo `0.3.0`).
2. Haz commit y crea la etiqueta: `git tag v0.3.0 && git push origin main v0.3.0`.
3. GitHub Actions compila el instalador, lo firma y lo publica en Releases con `latest.json`. Las copias instaladas lo detectan en las siguientes horas (o con Buscar actualizaciones).

Las actualizaciones se firman con la llave privada de `%USERPROFILE%\.tauri\lienzo.key`, guardada como secreto del repositorio (`TAURI_SIGNING_PRIVATE_KEY` y `TAURI_SIGNING_PRIVATE_KEY_PASSWORD`). **Respáldala:** sin ella no se pueden publicar actualizaciones que las copias instaladas acepten.
