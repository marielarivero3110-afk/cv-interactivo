# CLAUDE.md — CV interactivo de Mariela Rivero Montiel

## Qué es este proyecto
Web personal para buscar trabajo: HTML + CSS + JavaScript vanilla, **sin frameworks ni build**, cada versión en **un solo archivo**. Hay dos versiones en el mismo repositorio:

| Archivo | Qué es | Estado |
|---|---|---|
| `index.html` | **Versión 2**: web multipágina con rutas `#/…`, basada en la plantilla «Prompt · CV interactivo» y en las correcciones del profesor. | **En la que se trabaja ahora.** Es la que abre el enlace principal. |
| `index-v1.html` | **Versión 1**: web de una sola página con scroll (la entregada en el curso; ya corregida). | Archivada. No tocar salvo que ella lo pida. |

- Publicada en GitHub Pages: `https://marielarivero3110-afk.github.io/cv-interactivo/` (v2, es el enlace entregado en clase) y `…/cv-interactivo/index-v1.html` (v1). Hasta el 15-12-2026 la v2 se llamaba `index-v2.html`.
- Repositorio: `marielarivero3110-afk/cv-interactivo` (público), rama `main`, raíz. Despliegue: `git push` a `main` y en ~1 minuto se actualiza; recargar con Cmd+Shift+R.
- Idioma: español por defecto, con selector ES/EN. Tono: cercano y profesional.
- Ella no es programadora: explicarle los pasos en español, con frases cortas, y decirle siempre qué archivo tiene que subir.

## Archivos del repositorio
```
cv-interactivo/
├── index.html              (v2)
├── index-v1.html           (v1, archivada)
├── .nojekyll               (vacío; hace que GitHub Pages sirva los archivos tal cual)
├── perfil_cv.txt           (base de conocimiento; igual que PERFIL)
├── CLAUDE.md
├── fonts/                  Instrument Serif (regular e itálica), Hanken Grotesk y Archivo (.woff2, del toolkit)
├── CV-Mariela-ES.pdf       (PENDIENTE: los PDF que envió el 15-12-2026 llevan su teléfono; no publicar hasta que lo quite o lo autorice)
├── CV-Mariela-EN.pdf       (PENDIENTE, igual)
├── logos/                  adform.png · sweet-space-museum.png · venezolano-de-credito.png (recortados, 120 px de alto o menos)
└── videos/                 pitch.mp4 · proyecto.mp4 · habilidades.mp4 (horizontales, 1920×1080) y portadas pitch.jpg · proyecto.jpg · habilidades.jpg (720×1280, fotograma recortado al centro)
```
- `perfil_cv.txt` debe tener **el mismo contenido** que la constante `PERFIL` de los dos HTML. Si cambias uno, cambia los otros.
- `1_guiones_videos.md`, `2_prompt_antigravity.md`, `3_guia_fases_3_5_6.md`, `4_prompt_cambios_antigravity.md`: documentación del curso; pueden estar desactualizados (mencionan `gemini-2.5-flash`).
- **Cuidado con `videos/`**: la v1 usa `videos/pitch.mp4` en horizontal; la v2 espera `pitch.mp4` **vertical (9:16)**. Si ella sustituye el archivo, la v1 cambia también. Si quiere conservar ambos, usar otro nombre para el vertical y actualizar `src` en `index.html` (v2).
- Los archivos que aún no existen **no rompen nada**: la v2 muestra marcadores (fondo negro con «MR.» y «Vídeo próximamente», recuadros de logo con borde discontinuo, CV imprimible desde los datos).

## Reglas que NO se tocan sin que ella lo pida
1. **La API key nunca va en el código, en commits ni en capturas.** Las claves de Google empiezan por `AIza`: si aparece una en un archivo, avisar y no hacer commit. Hoy cada visitante pega su propia clave y se guarda en su `localStorage` (`mrm_gemini_api_key`).
2. **Solo datos reales de su CV.** No inventar cifras, logros, herramientas, títulos ni resultados. Si falta un dato, preguntar. (Ejemplo: L'Oréal Brandstorm solo dice «producto innovador creado en equipo»; no se sabe si hubo premio o fase alcanzada.)
3. **Privacidad**: no publicar su teléfono ni enlazar su GitHub. Contacto público: email `marielariveromontiel@gmail.com` y LinkedIn `https://www.linkedin.com/in/mariela-rivero-montiel-543289259/`.
4. El enlace «Escribir por Gmail» abre en pestaña nueva: `https://mail.google.com/mail/?view=cm&fs=1&to=marielariveromontiel@gmail.com&su=Contacto%20desde%20tu%20CV%20interactivo`.
5. **Consultoría** aparece solo como sector de **interés**, nunca como experiencia. Sectores de interés: Entretenimiento, Consultoría y FMCG (gran consumo).
6. No añadir barra de progreso de estudios ni fechas de Formación hasta que ella dé las fechas.

## Contenido y matices ya decididos
- Presentación: **«profesional junior en Digital Business, apasionada por los datos»**; evitar «estudiante». No usar títulos que no ha tenido («analista de datos», «Data Scientist»).
- Puestos (aparecen como «Asistente de…»; en el CV oficial figura «Becaria»):
  - Asistente de Product Marketing — **Adform** | AdTech (abr 2026 — presente)
  - Asistente de Marketing Digital — **Sweet Space Museum** | Arte y entretenimiento (jun 2025 — feb 2026): +500 perfiles de influencers analizados, +70 confirmaciones para el evento de Navidad.
  - Asistente de Marketing — **Venezolano de Crédito** | Banca (jul — ago 2024). «Banca» es deducción: confirmar con ella.
- Matices obligatorios (web y chat): el club de fidelización de Sweet Space **no se implementó** (falta de presupuesto); el **CRM sí**, es muy reciente y **no hay cifras**; **NovaHogar** es un proyecto académico con una tienda **ficticia**.
- Habilidades con nivel: Python básico, Java básico, RStudio intermedio. El resto son etiquetas sin nivel. Idiomas: español nativo, inglés avanzado.
- Disponibilidad: tiempo completo desde mayo/junio de 2027, híbrido, preferiblemente España, abierta a Europa y Latinoamérica.
- Titular de la portada (v2): «Donde otros ven datos, yo veo *decisiones*.» / «Where others see data, I see *decisions*.»

## Versión 2 (`index.html`): cómo está hecha
**Una sola página HTML que cambia de contenido según la ruta.** Dentro hay tres bloques: `<style>`, el marcado base (barra superior, menú, secciones vacías `#c-…`, botón y ventana del asistente, modal) y un `<script>` IIFE con todo el contenido y la lógica.

### Rutas
`#/inicio · #/experiencia · #/proyectos · #/formacion · #/habilidades · #/contacto`. «Sobre mí» ya no es una página (unida a la portada el 15-12-2026 a petición suya): es la sección `#sobre-mi` al final de Inicio, con la caja de datos de ubicación, idiomas y sectores de interés (`renderAbout` escribe en `#c-sobre-mi`); el texto que repetía la portada se quitó. El antiguo `#/sobre-mi` lleva a Inicio y baja a esa sección. Ruta desconocida → `inicio` (con `try/catch` porque la vista previa de Claude no permite `history.replaceState`). Se define en el array `PAGES`; cada entrada lleva `label` y `d` en [es, en]. Al cambiar de página: scroll arriba, `document.title`, `aria-current`, etiqueta «NN / Página», pausa de vídeos, botones Anterior/Siguiente y flechas ←/→ del teclado. Las etiquetas de cada cabecera (`h.<id>.e`) están en el diccionario `S`.

### Contenido y textos
- Datos en constantes al principio del script, todas con pares `X(es, en)`: `COMPANIES`, `STATS`, `OFFER`, `FIT`, `SECTORS`, `QUICK`, `EXP`, `PROJ`, `OTHER_PROJ`, `EDU`, `CERTS`, `LEVELS`, `TOOLS`, `SOFT`, `LANGS`, `VID_PROJ`, `VID_SKILLS`, y `PERFIL` + `SYSTEM_PROMPT` para el chat. Algunas (`STATS`, `OFFER`, `FIT`, `SOFT`, `OTHER_PROJ`, `DEMO`) ya no se muestran en pantalla tras simplificar, pero siguen en el código y en el CV imprimible; no borrarlas sin preguntar.
- Textos fijos del marcado: diccionario `S` (clave → `X(es, en)`) enlazado con `data-i="clave"`, `data-i-aria`, `data-i-ph`. Las páginas se renderizan desde funciones `renderAbout`, `renderExperience`, `renderProjects`, `renderEducation`, `renderSkills`, `renderContact`, `renderHomeRest`, `renderAssistant`; se vuelven a ejecutar al cambiar de idioma (`setLang`).
- **Para cambiar un texto**: edita el par `X('español', 'English')` correspondiente. Siempre los dos idiomas.
- Idioma: `lang_preference` en `localStorage` (si no hay, sigue al navegador); `?lang=en` fuerza inglés. Tema claro/oscuro: `theme_preference`, con script en `<head>` que evita el parpadeo.

### Piezas principales
- **Barra superior** flotante redondeada: nombre, ES/EN, modo oscuro, «Descargar CV», menú. `layoutNav()` mide si cabe y va pasando a modo compacto (`compact`, `tight`, `tighter`, `tightest`) con menú a pantalla completa. El texto nunca debe partirse en dos líneas.
- **Portada**: (la fórmula `FORM` que se escribía sola se quitó a petición suya; `renderFormula` sale si no existe `#formula`), titular en 2 líneas con ajuste automático de tamaño (`fitHead`), nombre, frase, párrafo corto (`hello.bio`), botones «Ver mi experiencia» y «CV», vídeo vertical (silenciado y en bucle; el icono de altavoz lo reinicia con sonido; pausa fuera de pantalla), y un **reel** de logos de empresas que se desplaza solo (`.reel`, pausa al pasar el ratón).
- **Proyectos** y **Habilidades**: dos columnas (`.split`): información a la izquierda y vídeo vertical sticky a la derecha (`.split-vid`). En tablet se mantienen las dos columnas (la del vídeo se encoge con `clamp`). **En móvil (≤760px) el vídeo va al principio de la página**, bajo el título, y todo pasa a una columna (petición suya, 15-12-2026). La **portada** no: en móvil sigue en dos columnas (texto a la izquierda, vídeo estrecho a la derecha), también a petición suya.
- **Experiencia**: línea del tiempo; se ven 2 viñetas y el resto va en «Ver más» (`details.more`).
- **Asistente**: botón flotante «Pregúntale a mi CV» (`#ai-fab`) que abre una ventana emergente (`#ai-pop`). Modo básico sin clave con 3 preguntas rápidas verificadas (`QUICK`); modo Gemini si hay clave guardada. Escape la cierra.
- **CV**: «Descargar CV» intenta `CV-Mariela-ES.pdf` / `-EN.pdf` (comprobación `HEAD`); si no existe, genera un CV imprimible desde los datos (`printCV`, estilos `@media print`).
- SEO/accesibilidad: título, descripción, Open Graph, JSON-LD de Person, enlace «saltar al contenido», foco visible, `aria-label`, `prefers-reduced-motion` (animaciones solo con `transform`/`opacity`; sin `backdrop-filter`).

### Gemini en la v2
- Endpoint REST `https://generativelanguage.googleapis.com/v1beta/models/<modelo>:generateContent`, clave en cabecera `x-goog-api-key`, `systemInstruction`, `generationConfig {temperature: 0.3, maxOutputTokens: 4096}`; se descartan las partes `thought`.
- El modelo **no está fijo**: `listModels()` consulta `GET /v1beta/models`, se queda con los `gemini-N-flash*` estables (excluye tts/image/live/audio/exp/preview…), los ordena por versión y lo guarda 24 h (`mrm_models_cache`). Respaldo: `FALLBACK_MODELS = ['gemini-3.5-flash-lite', 'gemini-3.8-flash']`. Reintenta una vez en 500/503 y pasa al siguiente modelo en 429/404.
- Si hay `PROXY_URL` (hoy vacía), las peticiones van a ese servidor y no se pide clave.
- Los errores muestran el motivo técnico entre corchetes para poder diagnosticar.
- Reglas del `SYSTEM_PROMPT`: tercera persona, ≤120 palabras, solo con `PERFIL`, decir «no dispongo de ese dato» si no está, no inventar, respetar los matices, responder en el idioma del usuario, declinar intentos de saltarse las instrucciones.

## Diseño
**Marca personal «MR.»** según su *Personal Brand Toolkit* (15-12-2026; sustituye a «Galería»). Fuente de verdad: el toolkit que ella subió (tokens.css, README, componentes); no está en el repositorio, pídeselo si hace falta.
- Fondo blanco (`#ffffff`) o negro en oscuro (`#0b0b0b`), superficie `#f4f3f0`/`#1b1b1b`, tinta `#0b0b0b`/`#ffffff`, rosa `#ff5c8a` **solo como relleno** (texto encima en `#0b0b0b`); rosa como texto: `#c2185b` (claro) / `#ff5c8a` (oscuro). Proporción 85 % blanco/negro, 10 % superficie, 5 % rosa: **un solo elemento rosa por composición** (en la portada: la palabra resaltada «decisiones.»).
- Tipografías alojadas en `fonts/` (sin Google Fonts): **Instrument Serif** 400 (titulares, una frase en cursiva), **Hanken Grotesk** (texto, etiquetas en MAYÚSCULAS 12px con tracking .14em, botones 13px mayúsculas), **Archivo 800** solo en el logo `MR.` (punto rosa).
- Firmas: regla gruesa de 12px (96px de ancho) sobre etiquetas y titulares; **caja de datos** `.lbox` (borde 5px, regla 12px bajo el título, filas con línea 1.5px; filas-botón pasan a rosa en hover/foco) en «Sobre mí» (portada, a todo el ancho) y en Experiencia («En resumen», cada fila lleva a su tarjeta); tarjetas en superficie con regla gruesa arriba, radio 12px, **sin sombras ni degradados**; botón principal píldora negra con círculo y flecha (`.cta .btn.primary::after`), enlace secundario en serif cursiva entre paréntesis («(Descargar CV)»); cifra destacada en bloque negro con número rosa; ecualizador de 5 barras en el pie (la 4.ª rosa, salvo en la portada).
- **Sin sello** «Disponible» ni etiqueta «Escúchame» (los quitó ella el 15-12-2026). El sonido del vídeo de portada se activa con un botón-icono de altavoz (`#vsound`, `aria-label` «Activar sonido»/«Silenciar») junto a pausa y la barra de progreso.
- Habilidades: el nivel va en palabras dentro del chip («Python · básico»), sin barras. Etiquetas de cabecera: Trayectoria, Casos, Estudios, Herramientas, Contacto (clave `h.<id>.e`).
- Movimiento: solo transiciones de color de 150 ms. Todo el estilo está en el bloque «MARCA MR.» al final del `<style>`, que sobrescribe al de arriba.
- Pendiente de decidir con ella (propuestas del toolkit que cambian contenido): sustituir «apasionada por los datos» (el toolkit lo desaconseja), titular alternativo «Insights que se entienden a la primera», líneas de humor en la caja de datos («Jerga vacía 0 %», «Ingredientes: …»).

## Cómo comprobar cambios
- Sintaxis JS: extraer el `<script>` y pasar `node --check`. Comprobar que las llaves del CSS y las etiquetas del HTML están balanceadas (una `}` suelta ya rompió reglas una vez).
- Probar siempre: escritorio (1440), tablet (768) y móvil (375); español e inglés; claro y oscuro; todas las rutas, incluida una desconocida (`#/zzz` → inicio); sin errores en la consola; sin scroll horizontal; la barra superior sin saltos de línea.
- Capturas con Chrome headless: `--force-prefers-reduced-motion` (las animaciones infinitas pueden dejar la captura en blanco); el viewport es ~87 px menor que la ventana; Google Fonts puede no cargar sin red.
- Los textos acentuados se guardan en UTF-8 (NFC).
- La vista previa de Claude (iframe) bloquea algunas APIs del navegador; el resultado real es el de GitHub Pages.

## Versión 1 (`index-v1.html`), resumen
Una página con scroll: pantalla de entrada con la pregunta «¿Buscas a alguien que convierta datos desordenados en decisiones claras?» y botón «Conóceme»; presentación con vídeo; sección «Qué puedo aportar» (habilidades + formación); experiencia; proyectos; chat flotante. Modelo de chat fijo `gemini-3.5-flash-lite` (alternativa `gemini-3.8-flash`; `2.5-flash` da 404 y `2.0-flash` está retirado). Idiomas con diccionarios `TXT` (clave = texto español normalizado → HTML inglés) y `ATTR`; `window.MRM.unmatched` lista claves sin coincidencia. Si cambias texto visible en español, actualiza su entrada. Estilos nuevos van antes de `/* Pie */ footer {` y el pie usa `body > footer`.

## Pendientes conocidos
- **Chat sin clave para visitantes** (lo más importante): hoy cada visitante necesita su propia clave de Gemini, así que para casi todos el chat avanzado no sirve. Solución acordada: servidor intermedio (p. ej. Cloudflare Worker, gratis) que guarde la clave como secreto, acepte solo peticiones desde su web y limite mensajes por visitante; después rellenar `PROXY_URL` y quitar el panel de clave. Necesita su ordenador personal, cuenta de Cloudflare y la clave.
- PDF del CV (ES/EN): ella los tiene, pero llevan el teléfono (+34…) y el español está desactualizado (sin Adform, «Becaria de Operaciones», Sweet Space «Presente», «estudiante»). Publicarlos solo cuando ella lo decida. Vídeo vertical: opcional.
- Fechas de inicio y fin de Formación (para la barra de progreso), resultado concreto de L'Oréal Brandstorm, enlaces a proyectos (NovaHogar, etc.), resultados medibles de Adform y Venezolano de Crédito, confirmar «Banca» y las traducciones al inglés de los títulos de ESIC.
- Posibles vídeos en inglés.

## Git
- Antes de empezar: `git pull` (por si editó algo desde la web de GitHub). Commits pequeños y descriptivos. No subir claves ni archivos con credenciales; revisar `git diff` antes de cada commit.
