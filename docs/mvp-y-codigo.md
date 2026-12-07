# Duo Pilates Studio — el MVP, sección por sección, y su código

Documento de referencia del sitio: qué es el MVP, qué hace cada pieza, con qué
código está hecha y qué tocar para cambiar cada cosa.

---

## 1. Qué es el MVP (y qué no es)

**Es** una landing one-page que existe para una sola cosa: que alguien que llega
desde Instagram o desde un link compartido termine escribiendo por WhatsApp para
reservar. Todo lo demás (marca, paquetes, horarios, ubicación) existe para que ese
clic sea fácil y se sienta del studio real.

**No es** (decisiones de alcance, no deudas técnicas):

| No tiene | Por qué |
|---|---|
| Login / cuentas | Nadie reserva con contraseña; el studio ya usa WhatsApp |
| Pagos online | Se cobra en el studio o por transferencia, no en la web |
| Base de datos | No hay nada que guardar: el mensaje de WhatsApp *es* el registro |
| Backend / API | La página es 100% estática en comportamiento |
| Blog / CMS | Una página, contenido fijo; se edita en el código |
| Analítica | No se carga ningún script de terceros ni cookies |

**Lo único "dinámico"** es el estado de la UI en el navegador: el menú móvil
abierto/cerrado y la pestaña de horarios seleccionada. Nada viaja al servidor.

**Stack:** TanStack Start 1.158 (React 19 + Vite 7) + Tailwind CSS v4 + TypeScript.
Se despliega como estático + una función SSR trivial en Netlify, o se sirve desde
la plataforma. Ninguna pieza depende de un servicio externo salvo Google Fonts y
el mapa embebido de Google.

**Archivos que importan** (todo el sitio son 3 archivos):

```
src/routes/__root.tsx   63 líneas   el <html>, <head>, fuentes, favicons, no-JS
src/routes/index.tsx  1.107 líneas  TODO el sitio: datos + 8 secciones
src/styles/app.css     212 líneas   paleta, formas, grano, animaciones
```

---

## 2. Sistema de diseño

### Paleta (manual de marca, pág. 13)

```css
--color-duo:      #5c6038;  /* BETTER TOGETHER — verde de marca, fondos oscuros */
--color-duo-deep: #474a2c;  /* verde profundo — hover de botones */
--color-morning:  #f8f9df;  /* MORNING GLOW — crema, fondos claros */
--color-warmup:   #9c9d71;  /* WARM UP — salvia, detalles y fondos suaves */
--color-spicy:    #7c4b29;  /* SPICY — terracota, acento puntual */
--color-ink:      #23281a;  /* verde casi negro — texto sobre salvia (5.38:1) */
```

`ink` no está en el manual: se añadió porque crema sobre salvia da 2.35:1 y no
pasa contraste. En la lámina del manual WARM UP y SPICY traen el hex repetido por
error; estos dos se midieron del arte vectorial del PDF.

### Tipografía

Una sola familia: **Inter** (400–900, de Google Fonts). Tres utilidades:

- `.font-display` — titulares, peso 800, tracking −0.02em
- `.font-sticker` — precios y stickers, peso 900
- `.kicker` — las líneas tipo "Better together": mayúsculas, tracking 0.2em

El script del manual (Bartleen Script) no es fuente web: vive dentro del logotipo,
que es una imagen.

### Formas y texturas (el "papel recortado" del manual)

```css
.blob-a / .blob-b     /* manchas orgánicas: border-radius asimétrico */
.sticker-shape        /* tarjetas: 30px 38px 26px 34px / 34px 26px 38px 28px */
.sticker-shape-sm     /* etiquetas pequeñas */
.pill-shape           /* botones: 22px 26px 20px 24px / 24px 20px 26px 22px */
.grain-overlay        /* grano fílmico fijo sobre TODA la página, opacity .05 */
.grain-local::after   /* grano dentro de una tarjeta, opacity .11 */
.wash-sage / .wash-duo /* degradados radiales suaves para romper el plano */
```

Ninguna esquina es un radio perfecto: todas son ligeramente desiguales, que es lo
que hace que se lea como recorte de papel y no como tarjeta de Bootstrap.

### Movimiento

- `.reveal` → aparición al hacer scroll (IntersectionObserver, 0.85 s, umbral 0.08)
- `.wiggle` → el precio "baila" al pasar el mouse o al enfocar la tarjeta
- `.floaty` → manchas que flotan 9 s en bucle
- `prefers-reduced-motion: reduce` desactiva todo y muestra el contenido de una

---

## 3. Los datos: una sola fuente de verdad

### WhatsApp — las dos constantes

```ts
const WHATSAPP_NUMBER  = "593993714411";        // sin +, sin espacios
const WHATSAPP_DISPLAY = "+593 99 371 4411";    // como se ve en pantalla
const SITE_URL = "https://a33bc727c580d488a6c5a729cd455f22.ctonew.app"; // ⚠ ver nota

const GENERAL_MESSAGE = "Hola Duo! Quiero reservar mi primera clase.";
const waLink = (message = GENERAL_MESSAGE) =>
  `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(message)}`;
```

**Los 13 botones salen de ahí.** Cambiar el número es editar una línea.

> ⚠ **`SITE_URL` hay que actualizarlo al pasar a dominio propio.** Solo se usa para
> que la imagen de preview (`og:image`) sea absoluta — WhatsApp no resuelve rutas
> relativas. Si el sitio vive en `duopilatesstudio.co`, esta constante debe decir
> ese dominio, o el preview al compartir saldrá sin imagen.

### Los 5 paquetes

```ts
const PACKAGES = [
  { name: "KEEP IT CASUAL", price: "$80",  detail: "4 clases",  cadence: "1x semana",
    blurb: "Go at your own pace. Sin culpas, sin presión.",
    blurbExtra: "Ideal para empezar o complementar tu rutina.",
    tone: "morning", rotate: "-rotate-[1.6deg]" },

  { name: "DUO FLOW",       price: "$140", detail: "8 clases",  cadence: "2x semana",  tone: "spicy",  rotate: "rotate-[1.4deg]" },
  { name: "OBSESSED",       price: "$180", detail: "12 clases", cadence: "3x semana",  tone: "duo",    rotate: "-rotate-[1.2deg]" },
  { name: "BESTIE STATUS",  price: "$280", detail: "20 clases", cadence: "5x semana",  tone: "morning", rotate: "rotate-[1.6deg]" },
  { name: "JUST YOU & ME",  price: "$25",  detail: "1 clase personalizada",
    cadence: "tu horario, tu ritmo", blurb: "All eyes on you.",
    tone: "spicy", rotate: "-rotate-[1.4deg]" },
];
```

Cada paquete tiene su `tone` (fondo/texto) y su `rotate` (la inclinación del
sticker). El mensaje de WhatsApp se genera con el nombre:

```tsx
href={waLink(`Hola Duo! Quiero el paquete ${pack.name}`)}
```

### Los 5 bloques de horario

```ts
const SCHEDULES = [
  { id: "am-lmv",     label: "AM BESTIES",  days: "Lun · Mié · Vie", times: ["7:00 AM", "8:00 AM", "9:00 AM"] },
  { id: "am-tj",      label: "AM BESTIES",  days: "Mar · Jue",       times: ["6:00 AM", "7:00 AM", "8:00 AM", "9:00 AM"] },
  { id: "pm-semana",  label: "PM BESTIES",  days: "Lun · Mié · Vie", times: ["4:00 PM", "5:00 PM", "6:00 PM"] },
  { id: "pm-tj",      label: "PM BESTIES",  days: "Mar · Jue",       times: ["5:00 PM", "6:00 PM", "7:00 PM"] },
  { id: "weekend",    label: "WEEKEND DUO", days: "Sábados",         times: ["8:00 AM", "9:00 AM"],
    badge: "Besties Only" },
];
```

### Contacto y ubicación

```ts
const INSTAGRAM_HANDLE = "@duo_pilatesstudio";
const INSTAGRAM_URL    = "https://instagram.com/duo_pilatesstudio";
const ADDRESS          = "Quito – Monteserrín (Corvo Plaza)";
const MAPS_QUERY       = "Corvo Plaza, Monteserrín, Quito";
const MAPS_EMBED       = `https://www.google.com/maps?q=${encodeURIComponent(MAPS_QUERY)}&output=embed`;
const MAPS_DIRECTIONS  = `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(MAPS_QUERY)}`;
```

---

## 4. Sección por sección

El orden del render (función `Home`, línea ~190):

```tsx
<Navbar /> <main id="inicio">
  <Hero /> <ThisIsDuo /> <Packages /> <Schedule /> <Location /> <FinalCta />
</main> <Footer /> <FloatingWhatsApp />
```

### 1 · Navbar (`<header>` fijo, líneas 352–465)

- Fija arriba, `z-50`, fondo verde al 92 % con `backdrop-blur` y sombra suave.
- **Móvil:** isotipo DUO (la marca reducida). **Escritorio:** logotipo completo.
- 4 anclas: Nosotros · Paquetes · Horarios · Ubicación. Cada una mide ≥44 px de alto.
- Botón **Reserva** (WhatsApp, mensaje general) siempre visible.
- **Menú móvil:** botón hamburguesa ↔ X, con `aria-expanded` y `aria-controls`.
  Se cierra al tocar un link, al tocar fuera (`pointerdown` fuera del header) y con
  `Escape`. Es lo que evita que quede abierto tapando la página.

### 2 · Hero (líneas 469–521)

- `min-h-[100svh]`: ocupa la pantalla completa incluso con la barra de Safari.
- Foto del reformer a pantalla completa con **3 capas encima**: velo verde al 62 %,
  degradado de abajo arriba y un `wash-duo`. La foto nunca compite con el texto.
- Píldora superior: **Monteserrín · Corvo Plaza · Quito** con punto salvia.
- H1: `WANNA FIND / YOUR DUO?` — `11vw` en móvil, `text-6xl`/`7xl` en escritorio.
- Bajada: *Pilates Reformer personalizado en Quito.* + **We know you. We've got you.**
- Dos acciones: **Find your match** (ancla a paquetes, crema) y **Reserva por
  WhatsApp** (verde). Ambas de 52 px de alto.

### 3 · This is Duo (`#nosotros`, líneas 599–712)

- Fondo crema con dos manchas salvia (una flotando) y lavado radial.
- Columna izquierda: H2 **This is Duo**, dos párrafos de marca y la promesa.
- Cuatro píldoras, el concepto de marca del manual: Connection · Balance ·
  Movement · Togetherness.
- Columna derecha: foto principal en forma de blob + foto pequeña de dos alumnas
  superpuesta, con etiqueta terracota **besties only** girada 8°.
- Debajo, **4 tarjetas de pilares** (los del manual de marca, pág. 5): BE KNOWN,
  FEEL HELD, GET PUSHED y FIND YOUR PEOPLE, con su copy literal —titular en
  inglés, cuerpo en español, etiqueta solo donde el manual la tiene (ATENCIÓN,
  RETO, YOUR PILATES PEOPLE) y línea de marca solo donde la tiene (BE KNOWN,
  FEEL HELD). Cada una con icono de línea dibujado en SVG a mano. 1 columna en
  móvil, 2 en tablet, 4 en escritorio; entran escalonadas (90 ms de retardo entre
  una y otra).

### 4 · Find your match (`#paquetes`, líneas 693–786)

- Fondo verde DUO con lavado y mancha salvia flotante.
- Cabecera: kicker *Flexible… in more ways than one* + H2 **Find your match** +
  "Tu próximo paso empieza aquí / Elige tu paquete… / Así de fácil."
- **5 stickers**: 1 columna en móvil, 2 en tablet, 3 en escritorio. Cada uno con
  su inclinación, su color y sombra dura desplazada (`9px 11px`).
- Al pasar el mouse: se endereza (`hover:rotate-0`), sube 4 px y el precio hace
  el *wiggle*. Ese es el detalle que hace que se sientan stickers y no tarjetas.
- Botón **Make it official** por paquete → WhatsApp con el nombre del paquete.
  El color del botón cambia según el fondo del sticker (sobre terracota usa tinte
  verde: el crema bajaba el contraste a 4.26:1).
- Cierre: H3 **Let's make this a thing** + botón *Wanna make it official?*

### 5 · Horarios (`#horarios`, líneas 800–922)

- Fondo crema con lavado salvia.
- H2: **So… when are we meeting?**
- **5 pestañas** (una por bloque) con `role="tab"`, `aria-selected` y navegación
  con flechas ←/→ (roving tabindex, foco real). Cada pestaña conserva la
  inclinación de los stickers y se endereza al pasar el mouse.
- Panel: título del bloque, días, y las horas como píldoras. El bloque de fin de
  semana lleva la etiqueta **Besties Only**.
- Cierre: H3 **Pick your match** + botón *So… when are we meeting?*
- Nota fija: "Grupos reducidos: tu lugar se reserva por WhatsApp."

### 6 · Ubicación (`#ubicacion`, líneas 926–976)

- Fondo salvia con mancha crema.
- Kicker *Nos vemos en el reformer* + H2 con la dirección completa.
- **Mapa de Google embebido** en un marco sticker con borde crema y sombra dura,
  280 px en móvil / 400 px en escritorio, `loading="lazy"`.
- Dos botones: **Cómo llegar** (abre Google Maps con la ruta) y **Reserva por
  WhatsApp**.

### 7 · CTA final (líneas 980–1011)

- Fondo verde con lavado y mancha flotante.
- Kicker **Better together**, H2 **¿Lista para tu primera clase?**, y
  "Estamos aquí para ti / Escríbenos y te ayudamos con todo: horarios,
  disponibilidad y cómo llegar a DUO."
- Botón **Reserva por WhatsApp** + línea *Respuesta rápida · +593 99 371 4411*
  (el número se imprime desde la constante).
- Cierra con una **onda SVG** que empalma con el footer crema.

### 8 · Footer (líneas 1015–1091)

- Tres columnas: marca + descripción (*Pilates Reformer, a tu ritmo y a tu medida.
  / Grupos reducidos, atención personalizada y besties incluidos*) · **Síguenos**
  (Instagram + WhatsApp con el número visible) · **Dónde** (dirección + Cómo llegar).
- Abajo: *we know you. we've got you.* y el copyright.
- `pb-32`: deja aire para que el botón flotante nunca tape el contenido.

### Flotante de WhatsApp (líneas 1095–1107)

- Círculo verde WhatsApp de 56 px, abajo a la derecha, `z-60`.
- Respeta el *safe area* del iPhone (`env(safe-area-inset-*)`).
- Es el decimotercer enlace a WhatsApp y el que más se usa en móvil.

---

## 5. Detalles que no se ven pero se notan

**Accesibilidad**
- Todos los botones/enlaces ≥44 px de alto (la mayoría 48–56 px).
- `aria-label` en cada enlace que solo muestra un icono.
- Foco visible: contorno terracota de 3 px con separación.
- El menú móvil se cierra con Escape y al tocar fuera.
- Las pestañas de horario son un tablist real (teclado incluido).
- Sin JS, un `<noscript>` fuerza `.reveal` a visible: nunca queda una página en blanco.

**Rendimiento**
- Fotos en WebP con `srcset` (800/1400 para el hero, 700/1024 y 320/480 las otras).
- El hero lleva `fetchPriority="high"`; todo lo demás `loading="lazy"`.
- HTML de ~52 KB, imágenes de 9–49 KB cada una.
- Cero librerías de animación: IntersectionObserver y CSS.

**SEO y compartir**
- `<title>`, description, Open Graph completo, `og:locale = es_EC`,
  `twitter:card = summary_large_image` y `og.jpg` de 1200×630.
- `theme-color` verde DUO (la barra del navegador móvil se tiñe de marca).
- Favicon claro, favicon oscuro y apple-touch-icon.

---

## 6. Recetas: cómo cambiar cada cosa

| Quiero… | Toco |
|---|---|
| Cambiar el número de WhatsApp | `WHATSAPP_NUMBER` + `WHATSAPP_DISPLAY` |
| Cambiar un mensaje prellenado | el `waLink(...)` de ese botón, o `GENERAL_MESSAGE` |
| Cambiar precios o paquetes | el array `PACKAGES` |
| Cambiar horarios | el array `SCHEDULES` |
| Cambiar textos de marca | `ThisIsDuo` (pilares en `PILLARS`) |
| Cambiar fotos | `src/assets/raw/` + `bun run optimize:images` |
| Cambiar el dominio | `SITE_URL` (para el preview) y el DNS |
| Cambiar Instagram o dirección | las constantes de contacto |

Cualquier cambio de contenido: editar → `bun run build` → publicar. El número y los
mensajes están centralizados a propósito para que no haya que buscarlos por el HTML.
