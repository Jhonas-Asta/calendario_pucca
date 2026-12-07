# Calendario de Adviento personalizable

Experiencia estática para GitHub Pages, sin cuentas, servidor de aplicación ni seguimiento. Se eligió HTML, CSS y JavaScript nativos para que el proyecto no requiera compilación ni dependencias externas. Incluye un regalo animado, una foto que se encoge frente a una estrella giratoria, una nota breve con pausa, una pantalla de paquetes numerados y una cuadrícula irregular con el día 24 destacado. Tiene adornos vectoriales originales, luces y nieve animadas, iconos de Navidad en cada cajita, un patrón de invierno en el panel verde y un mosaico compacto de 7 × 4 cajitas en escritorio (el día 1 ocupa dos espacios y el 24 cuatro), y un álbum de 24 pegatinas ilustradas con diseños distintos que se va llenando al abrir los regalos.

## Personalizar

Toda la configuración editable está en `data/calendar.json`:

- `title`, `recipient` y `sender`: título, destinatario y firma.
- `startDate`: primer día, en formato `AAAA-MM-DD`. El día 1 abre en esa fecha y los demás días a medianoche local según `timeZone`.
- `timeZone`: identificador IANA, por ejemplo `America/La_Paz` o `Europe/Madrid`.
- `photo`: ruta relativa a la foto principal. Copia una foto propia a `assets/`, por ejemplo `assets/nuestro-recuerdo.jpg`, y cambia el valor. Si falta, aparece una ilustración temporal original y rotulada.
- `photoAlt`: descripción accesible de la imagen.
- `introMessage`: nota breve que aparece sobre la foto durante la animación; personalízala si quieres.
- `letter.greeting`, `letter.paragraphs` y `letter.signature`: saludo, párrafos y firma. La carta completa se puede abrir desde la pantalla de regalos. Escribe cada párrafo como elemento separado de la lista; se admiten tildes y ñ.
- `colors`: colores en formato hexadecimal para papel, tinta, bosque, rojo, dorado y rosa.
- `calendarOrder`: orden visual de los números en las dos cuadrículas; coloca los 24 números en la secuencia que prefieras.
- `days`: objetos para los días. Cada uno tiene `day`, `type`, `title` y `content`. Tipos disponibles: `message`, `photo`, `video`, `link`, `audio` y `activity`. Agrega `src` para imagen, vídeo o audio; `alt` para imagen; `url` para enlace. Las rutas son relativas al proyecto. Puedes fijar una apertura distinta con `availableFrom: "AAAA-MM-DD"`.
- `reopenDays`: `true` permite volver a abrir días ya visitados; al abrir cada regalo se gana su pegatina para el álbum. La colección queda guardada localmente en ese navegador. `false` los marca como visitados en ese navegador y los deja cerrados al volver. Ese estado se guarda solo en el almacenamiento local del navegador.

El contenido personal de ejemplo es ficticio y está marcado en la carta. No subas fotos o vídeos personales a un repositorio público a menos que quieras que cualquiera con el enlace pueda verlos.

## Probar localmente

No abras `index.html` con doble clic: el navegador bloquea la lectura del JSON desde una dirección `file://`. En Windows, haz doble clic en `iniciar-local.bat`. Se abrirá el navegador en [http://127.0.0.1:8000](http://127.0.0.1:8000) y una ventana de terminal con el servidor; déjala abierta mientras previsualizas el sitio y pulsa Ctrl+C para detenerlo.

Si prefieres iniciarlo manualmente, abre una terminal en esta carpeta, ejecuta `python -m http.server 8000` y visita [http://localhost:8000](http://localhost:8000). Si ya tenías abierto `index.html` directamente, cierra esa pestaña y usa la nueva dirección local.

Para comprobar días futuros, cambia temporalmente `startDate` a una fecha futura. Para revisar el estado final, establece una fecha pasada cuyo último día (incluido el día 24 o el mayor día configurado) también haya pasado. Devuelve la fecha deseada al terminar.

## Publicar en GitHub Pages

1. Crea un repositorio en GitHub y sube `index.html`, `styles.css`, `app.js`, `data/` y `assets/` conservando las carpetas.
2. Abre **Settings → Pages** en el repositorio.
3. En **Build and deployment**, elige **Deploy from a branch**, selecciona `main` (o la rama que uses) y la carpeta `/ (root)`. Guarda.
4. Espera a que GitHub Pages indique la dirección publicada. La página funciona tanto en un dominio de usuario como en la subruta de un repositorio porque todas las rutas son relativas.

## Referencia revisada

Pude abrir `hastael24.com` en el navegador. La página encontrada ya estaba desplazada hasta el calendario de ejemplo. En esa vista observé el encabezado fijo con marca, flecha de regreso y control de sonido; un texto que presenta el calendario de muestra; el nombre de destinataria y remitente; 24 cajones en cuadrícula y orden visual irregular; cajones futuros cerrados con candado, otros disponibles y algunos con marca de abiertos; una tarjeta destacada para el día 24; un aviso relacionado con abrir cajones y un botón de álbum. También se mostraba un aviso de ejemplo con el día abierto y su contenido.

No pude regresar a la pantalla anterior ni verificar de primera mano el flujo de regalo, foto, carta, animaciones o adaptación a otros tamaños en esa sesión. Por eso el recorrido de este proyecto se diseñó según los requisitos del encargo y no se atribuye a la referencia.

## Funciones y límites

- Recorrido con teclado, foco visible, botones con etiquetas y avisos de estado para lector de pantalla.
- Respeta `prefers-reduced-motion`; los días futuros no exponen su contenido antes de abrirse.
- Las sorpresas se presentan en un diálogo que se cierra con Escape, el botón de cierre o el clic fuera.
- El calendario usa la fecha de la zona horaria configurada. Al terminar el periodo, muestra una pantalla final.
- No se envían datos a ningún servicio. La marca de días visitados cuando `reopenDays` es `false` solo existe en el almacenamiento local de ese navegador; no se sincroniza entre dispositivos ni navegadores.
- Un calendario puramente estático no puede ocultar secretos frente a alguien que inspeccione los archivos publicados: el JSON con los contenidos se descarga al navegador. El bloqueo es una regla de experiencia, no una protección para información confidencial.

