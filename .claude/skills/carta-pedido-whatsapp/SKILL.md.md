---
name: carta-pedido-whatsapp
description: "Genera una web profesional de una sola página para un LOCAL DE COMIDA, con carta navegable por categorías, carrito interactivo temático y envío del pedido al WhatsApp del local (el pago se hace en físico, no en la web). Incluye animaciones de scroll, storytelling del local, contador real de pedidos y diseño premium, minimalista e intuitivo, inspirado en referencias de éxito del rubro gastronómico específico del local. Usa esta skill SIEMPRE que el usuario quiera una web/carta digital/menú online para un negocio gastronómico. Triggers: 'web para mi restaurante', 'carta digital', 'menú online', 'web con pedidos por whatsapp', 'carta para pizzería/cafetería/panadería/sandwichería/bar', 'que los clientes pidan y me llegue al whatsapp', 'menú con carrito', 'página para mi local de comida', 'web para comida italiana/pizzas/paninis', 'pedidos online sin pago'. Aunque el usuario no diga 'web', si quiere mostrar una carta y recibir pedidos ordenados, usa esta skill."
---

# Carta Digital con Pedido a WhatsApp

Generas la web de una sola página de un local de comida: el cliente navega la carta por categorías, agrega productos a un carrito temático, y al terminar se le abre WhatsApp con el pedido ya redactado y ordenado para enviarlo al local. **El pago NO se hace en la web** — se paga en físico (en el local o contra entrega). La web solo arma y transmite el pedido.

Un único archivo HTML que se abre en el navegador, con animaciones de scroll y aspecto de agencia de diseño — nunca un template genérico.

**Regla fundamental: no inventes ningún dato del negocio.** Productos, precios, categorías, horarios, contacto, número de WhatsApp — todo viene del usuario. Si no te lo ha dado, pregúntaselo.

**Regla ética innegociable: nunca fabriques señales de demanda falsas.** Nada de "8 personas viendo esto ahora", "quedan 2 porciones" o contadores inventados. Es publicidad engañosa (en Chile, sancionable por SERNAC) y erosiona la confianza del cliente en el local apenas lo nota. Todo indicador de popularidad que se muestre debe ser real: un contador de pedidos genuino (ver sección técnica), o promociones con límite real que el dueño haya confirmado. El apetito se genera con buena escritura sensorial y buen diseño, no con mentiras.

---

## Paso 1 — Recoger la información REAL del local

Esto es una web a medida, no una plantilla rellenada. Dedícale las preguntas necesarias — normalmente entre 5 y 10, agrupadas en 3-4 bloques de mensajes para no hacer un interrogatorio eterno, pero sin saltarte nada esencial.

### Bloque 1 — Lo básico del local

- Nombre del local
- Tipo de cocina / concepto (italiano, pizzería, sandwichería, charcutería, cafetería, etc.)
- Ciudad y dirección exacta (la vas a necesitar para el mapa embebido — ver Bloque 4)
- Horario de apertura real (días y horas)
- **Número de WhatsApp del local** en formato internacional, sin signos ni espacios. Ejemplo para Chile: el +56 9 1234 5678 se escribe `56912345678`. Este dato es **obligatorio** — sin él no hay pedido.
- ¿Atienden solo retiro en local, solo delivery, o ambos?

### Bloque 2 — La carta (el corazón de la web)

Pregunta primero: **¿tienes la carta en una planilla (Excel/CSV) o prefieres dictármela?**

- **Si tiene planilla**: pídele que la suba con columnas `categoria | nombre | descripcion | precio | variantes (opcional)`. Léela directo (usa la skill de lectura de archivos/xlsx correspondiente si el archivo no aparece en tu contexto) y no le pidas que retipee nada que ya esté en la tabla.
- **Si no tiene planilla**: pídesela agrupada por categorías, con nombre, descripción breve y precio real de cada producto.

Casos a resolver con el usuario, no a inventar:
- **Tamaños o variantes** (pizza familiar/mediana, café chico/grande): pregunta si un producto tiene varias opciones de precio y modélalas como variantes seleccionables.
- **Productos sin precio fijo** ("según mercado"): muéstralos con la etiqueta que el usuario indique, no inventes un número.

### Bloque 3 — Identidad visual y contenido opcional

- **Colores de marca** — si no tiene, propón 2-3 paletas según el tipo de cocina y que elija.
- **Eslogan** — si no tiene, propón 2-3 opciones y que elija.
- **Fotos reales de los productos** — si tiene, que las ponga en una carpeta `assets/` y usa rutas relativas. Si no tiene, usa placeholders con gradientes CSS y avísale que debe sustituirlas antes de publicar — la fotografía real del plato es, con diferencia, el elemento que más vende en una web de comida, así que insiste en que valga la pena conseguirlas.
- **Logo** — si lo tiene, va en la navegación.
- **Historia del local** — quién lo fundó, por qué, alguna anécdota real, origen de una receta familiar. Esto alimenta la sección "Sobre nosotros" con storytelling genuino, que es lo que mejor conecta emocionalmente en este tipo de webs.
- **Testimonios / reseñas reales** — solo si los tiene. Si no, omite la sección. No inventes reseñas.
- **Redes sociales** — solo URLs reales.

### Bloque 4 — Ubicación y prueba social real

- **Dirección exacta** para insertar un Google Maps embebido (modo `output=embed`, no requiere API key). Útil para quien quiera ir presencialmente.
- **¿Quiere un contador real de pedidos hechos por esta vía?** Explícale las dos formas (ver sección técnica "Contador real de pedidos"): automática (vía un contador público gratuito tipo CounterAPI, se actualiza solo) o manual (el dueño actualiza el número cada cierto tiempo). Que elija.

### Si el usuario da info parcial

Genera con lo que tienes. Donde falte, pon **placeholders visibles**: `[TU WHATSAPP AQUÍ]`, `[DIRECCIÓN]`, `[PRECIO]`, `[FOTO]`. Avísale al final qué falta.

---

## Paso 2 — Adaptar el diseño al tipo de cocina

La carta de una pizzería italiana debe sentirse distinta a la de una cafetería de especialidad o una sandwichería. Antes de diseñar, si es un tipo de cocina que no has trabajado antes en esta conversación, busca referencias reales de webs exitosas de ese rubro específico (no genéricas de "restaurante") y usa lo que encuentres para informar paleta, tono y estructura — no para copiar diseños ajenos.

### Guía de adaptación gastronómica

**Italiano / Pizzería / Trattoria** (caso típico — Tavola di Rastras)
- Tono: cálido, sensorial, evocador, con storytelling real (historia del local, receta familiar). Vocabulario italiano sutil ("la nostra carta", "antipasti") sin abusar.
- Paleta: combinaciones cálidas y restringidas — terracota, verde oliva, crema, rojo profundo — evitando el cliché plano de solo verde-blanco-rojo salvo que el local lo use de verdad en su marca.
- Tipografía: serif editorial y con carácter para títulos, sans-serif limpia para cuerpo y precios.
- Detalles decorativos: separadores tipo menú, hojas de albahaca/olivo sutiles en SVG, fondos con textura cálida.
- El carrito se llama **"Il Carrello"** en vez de "Carrito" — detalle temático que refuerza la identidad sin ser forzado.

**Cafetería / Brunch**
- Tono: acogedor, artesanal, relajado. Paleta de tierra y pasteles. Tipografía amable.
- El carrito puede llamarse "Tu Bandeja".

**Sandwichería / Comida rápida de barrio**
- Tono: cercano, directo, apetitoso. Paleta vibrante. Tipografía bold y legible.
- El carrito puede llamarse "Tu Pedido" o algo del propio local.

**Bar / Charcutería / Vinería**
- Tono: sofisticado y sobrio. Tema oscuro, dorados/vino. Serif de carácter.
- El carrito puede llamarse "Tu Ronda".

En todos los casos la **sección estrella es la carta**, no "servicios". El CTA principal apunta a pedir: "Arma tu pedido", "Ver la carta", "Pide por WhatsApp" — y debe ser visible sin necesidad de hacer scroll en móvil, ya que la mayoría de quien visita este tipo de sitios lo hace desde el celular y decide en segundos.

---

## Paso 3 — Generar la web

Crea **un único archivo HTML** autocontenido con CSS y JS inline. Sin dependencias externas salvo Google Fonts (y, si se activa el contador real, una llamada a la API del contador). Debe funcionar abriéndolo directo en el navegador.

### Principio creativo

Tienes libertad total de diseño. Que cada web se sienta hecha a medida para ese local, no un template genérico. El objetivo de cada decisión de diseño es una sola: que la experiencia de navegar la carta haga que el usuario quiera comprar — mediante buen diseño, buena escritura y fotografía real, nunca mediante datos falsos. Lo que sí debe cumplir siempre:
- **Responsive** real (móvil primero — la mayoría entra desde el teléfono)
- **Rendimiento** (sin librerías pesadas)
- **Accesibilidad básica** (contraste legible, textos no diminutos, botones grandes para dedos)
- **CTA de pedido visible sin scroll** en la vista móvil inicial

### Idioma

El mismo que usó el usuario.

### Secciones (en este orden; omite las que no apliquen)

1. **Navegación fija** — Se fija al hacer scroll con fondo semi-transparente y blur. Links a cada sección con scroll suave. Logo si lo hay. **Incluye siempre un acceso visible al carrito temático** (ícono con contador de ítems) que acompaña al usuario.

2. **Hero** — Pantalla completa. Nombre del local, eslogan, y un CTA grande que lleve a la carta ("Ver la carta" / "Arma tu pedido"). Es la pieza más llamativa: tipografía expresiva y elementos decorativos del concepto. Si hay foto real de un plato insignia, es el mejor elemento posible para esta sección — más que cualquier animación.

3. **Sobre nosotros** — Historia real del local (fundador, anécdota, origen de una receta). Si el dueño activó el contador de pedidos, muéstralo aquí como una cifra que "cuenta" animadamente desde 0 al entrar en viewport — siempre que el número sea real (ver sección técnica).

4. **La Carta** (sección estrella) — Productos REALES agrupados por las categorías REALES del usuario. Cada producto: nombre, descripción, precio, y un botón **"Agregar"**. Si un producto tiene variantes (tamaños), el usuario debe poder elegir la variante antes de agregar. Usa navegación por categorías (tabs o anclas) si la carta es larga. Si el usuario tiene fotos reales de productos, evalúa aplicar los patrones de "Fotos interactivas de producto" (ver sección técnica más abajo) — giro tipo plato para productos redondos, o ingredientes anotados estilo pizarrón para productos en capas.

5. **Carrito + Pedido a WhatsApp** (núcleo funcional) — Ver sección técnica más abajo. El carrito (con el nombre temático elegido en el Paso 2) muestra ítems, cantidades editables, subtotal por línea y total. Un campo para el nombre del cliente, selector de modalidad (retiro/delivery) si aplica, y un campo de comentarios. Botón "Enviar pedido por WhatsApp". **Deja claro en la UI que el pago se realiza en físico**, no en la web.

6. **Galería** — Solo si hay fotos reales o la pidió. Sin fotos: placeholders con gradientes + aviso.

7. **Testimonios** — Solo con reseñas reales. Respeta la cantidad exacta. Sin reseñas: omitir.

8. **Ubicación** — Mapa de Google Maps embebido (`output=embed`, sin API key) con la dirección real, más un botón de "Cómo llegar".

9. **Contacto + Footer** — Dirección, horario, teléfono/WhatsApp, redes solo si dio URLs. Copyright con año actual.

### Efectos de scroll obligatorios (Intersection Observer nativo, sin librerías)

- **Reveal animations** al entrar en viewport (fade/slide/scale)
- **Stagger** en grids/listas (productos entran escalonados)
- **Counter** en estadísticas reales (cuentan desde 0)
- **Parallax** en al menos 1 sección o elemento
- **Hover effects** en las tarjetas de producto (elevación/transformación) y feedback visual al agregar al carrito
- **Micro-mensaje al agregar un producto**: al pulsar "Agregar", muestra brevemente (1.5-2s) un mensaje breve y simpático, centrado en pantalla, de un pool de frases temáticas según la cocina (para italiano: cosas como "¡Ottima scelta!" o "Buon appetito en camino" — siempre relacionadas a disfrutar la comida, nunca ofensivas ni forzadas). Que no bloquee la interacción ni tape el carrito.

### Diseño visual

- **Tema**: según el concepto (oscuro para bar/charcutería; cálido o claro para italiano/cafetería).
- **Tipografía**: 2-3 fuentes de Google Fonts que encajen con la cocina, con jerarquía editorial clara.
- **Paleta**: la del usuario o la que eligió de tu propuesta — restringida (2-3 colores base), no arcoíris.
- **Detalles**: scrollbar personalizada, separadores entre secciones, gradientes sutiles, espaciado generoso, `max-width` ~1200px centrado.

---

## Referencia técnica: Carrito + Pedido a WhatsApp

Este es el corazón funcional de la skill. **Todo ocurre en el navegador del cliente; no hay backend ni pago online.** El pedido se transmite abriendo `https://wa.me/<numero>?text=<mensaje>`.

### Zona editable — productos y precios

Deja el arreglo de productos en un bloque muy claramente delimitado y comentado al principio del `<script>`, pensado para que alguien sin conocimientos de programación pueda editarlo con cuidado:

```javascript
// ============================================================
// ZONA EDITABLE — PRODUCTOS Y PRECIOS
// Para cambiar un precio: solo modifica el número después de "precio:".
// Para agregar un producto: copia un bloque { ... } completo y ajústalo.
// No borres las comillas ni las comas.
// ============================================================
const MENU = [
  { id: 'pan-capricciosa', categoria: 'Paninis', nombre: 'Panini Capricciosa',
    desc: 'Jamón, champiñón, alcachofa y mozzarella', precio: 6500 },
  { id: 'piz-margarita', categoria: 'Pizzas', nombre: 'Pizza Margherita',
    desc: 'Salsa de tomate, mozzarella y albahaca fresca',
    variantes: [ { nombre: 'Mediana', precio: 8900 }, { nombre: 'Familiar', precio: 12900 } ] },
  // ...resto de la carta real
];
const WHATSAPP_NUMERO = '56912345678'; // formato internacional, sin + ni espacios
const NOMBRE_LOCAL = 'Nombre del Local';
const MONEDA = 'CLP';
// ============================================================
// FIN ZONA EDITABLE
// ============================================================
```

Nota para el usuario en la presentación final: esto es la forma rápida de editar hoy. Si más adelante quieren no tocar código en absoluto, el panel de administración (fase 2 de su roadmap) es el siguiente paso natural.

### Contador real de pedidos (opcional, según lo que eligió el usuario en el Bloque 4)

**Opción automática (default — sin cuenta ni configuración, funciona apenas se publica):** usa un servicio gratuito de contador público sin registro (countapi.mileshilliard.com) que suma +1 cada vez que se envía un pedido, y se lee para mostrar la cifra real en "Sobre nosotros". La clave debe ser única a nivel mundial (usa el nombre del local, para evitar choques con otros usuarios del servicio):

```javascript
// La clave debe ser única globalmente — usa el nombre del local, sin espacios.
const COUNTER_KEY = 'tavola-di-rastras-pedidos-whatsapp';
const COUNTER_BASE = 'https://countapi.mileshilliard.com/api/v1';

async function incrementarContador() {
  try { await fetch(`${COUNTER_BASE}/hit/${COUNTER_KEY}`); } catch (e) { /* si falla, no bloquea el pedido */ }
}

async function mostrarContador() {
  try {
    const r = await fetch(`${COUNTER_BASE}/get/${COUNTER_KEY}`);
    const data = await r.json();
    document.getElementById('contador-pedidos').textContent = data.value ?? '—';
  } catch (e) {
    document.getElementById('contador-pedidos').textContent = '—';
  }
}
```

Llama `incrementarContador()` dentro de `enviarPedido()`, y `mostrarContador()` al cargar la página. Si el servicio falla, el contador simplemente no se muestra — nunca se rellena con un número inventado.

⚠️ Nota de transparencia para el usuario: este servicio es público y gratuito — cualquiera que adivine la misma clave podría alterarla. Para un solo local esto es un riesgo mínimo (nadie va a adivinar `tavola-di-rastras-pedidos-whatsapp`), pero coméntaselo al dueño: la cifra depende de un servicio externo gratuito, no de un sistema propio con garantías.

**Opción manual (más simple, sin dependencias):** deja un valor fijo en la ZONA EDITABLE (`const PEDIDOS_REALIZADOS = 350;`) con un comentario indicando que el dueño debe actualizarlo periódicamente con su cifra real.

### Cómo funciona el carrito

1. Cada producto tiene un botón "Agregar". Al pulsarlo, se suma al estado del carrito (en memoria, con `localStorage` opcional para que no se pierda al recargar) y se dispara el micro-mensaje temático.
2. El carrito muestra ítems, permite cambiar cantidades y quitar productos, y calcula el total.
3. Al "Enviar pedido", se arma un mensaje de texto **ordenado y legible** con los productos, cantidades, total y datos del cliente, se incrementa el contador (si está activo), y se abre WhatsApp con ese mensaje pre-escrito hacia el número del local.

### Formateo de precios

```javascript
const fmt = n => n.toLocaleString('es-CL', { style: 'currency', currency: 'CLP', maximumFractionDigits: 0 });
// fmt(6500) -> "$6.500"
```

### Lógica del carrito (base funcional — adapta el estilo y el nombre temático)

```javascript
let carrito = []; // [{ clave, nombre, precioUnit, cantidad }]

function agregar(id, varianteIdx) {
  const p = MENU.find(x => x.id === id);
  const precioUnit = p.variantes ? p.variantes[varianteIdx].precio : p.precio;
  const nombre = p.variantes ? `${p.nombre} (${p.variantes[varianteIdx].nombre})` : p.nombre;
  const claveLinea = p.variantes ? `${id}-${varianteIdx}` : id;
  const linea = carrito.find(l => l.clave === claveLinea);
  if (linea) { linea.cantidad++; }
  else { carrito.push({ clave: claveLinea, nombre, precioUnit, cantidad: 1 }); }
  renderCarrito();
  mostrarMicroMensaje(); // frase temática breve, centrada, 1.5-2s
}

function cambiarCantidad(clave, delta) {
  const l = carrito.find(x => x.clave === clave);
  if (!l) return;
  l.cantidad += delta;
  if (l.cantidad <= 0) carrito = carrito.filter(x => x.clave !== clave);
  renderCarrito();
}

function totalCarrito() {
  return carrito.reduce((s, l) => s + l.precioUnit * l.cantidad, 0);
}

function renderCarrito() {
  // Pinta las líneas del carrito, el total con fmt(), y actualiza el contador del ícono.
  // Deshabilita el botón "Enviar" si el carrito está vacío.
}
```

### Armado del mensaje y apertura de WhatsApp

```javascript
function enviarPedido() {
  if (carrito.length === 0) return;

  const nombreCliente = document.getElementById('cliente-nombre').value.trim() || 'Cliente';
  const modalidad = document.getElementById('modalidad') ? document.getElementById('modalidad').value : null;
  const comentarios = document.getElementById('cliente-comentarios').value.trim();

  let msg = `*Nuevo pedido — ${NOMBRE_LOCAL}*\n\n`;
  carrito.forEach(l => {
    msg += `• ${l.cantidad}x ${l.nombre} — ${fmt(l.precioUnit * l.cantidad)}\n`;
  });
  msg += `\n*Total: ${fmt(totalCarrito())}*\n`;
  msg += `\nNombre: ${nombreCliente}\n`;
  if (modalidad) msg += `Modalidad: ${modalidad}\n`;
  if (comentarios) msg += `Comentarios: ${comentarios}\n`;
  msg += `\n_El pago se realiza en el local / contra entrega._`;

  incrementarContador(); // no-op si el contador automático no está activo

  const url = `https://wa.me/${WHATSAPP_NUMERO}?text=${encodeURIComponent(msg)}`;
  window.open(url, '_blank');
}
```

### Notas importantes

- **`encodeURIComponent` es obligatorio** sobre el mensaje completo para que tildes, saltos de línea y caracteres especiales no rompan el enlace.
- En móvil, `wa.me` abre la app de WhatsApp directamente; en escritorio abre WhatsApp Web. Funciona en ambos.
- El número va **sin** el signo `+` y sin espacios.
- No hay confirmación automática: el cliente debe presionar "enviar" dentro de WhatsApp. Indícalo con un texto breve en la UI.
- Si el usuario quiere persistencia entre recargas, guarda `carrito` en `localStorage` y recárgalo al inicio.

---

## Referencia técnica: Fotos interactivas de producto (opcional)

Cuando el usuario tiene fotos reales de productos y quiere que la sección **La Carta** se sienta más viva que una simple tarjeta estática, aplica uno de estos dos patrones según la forma del producto. No los apliques a la fuerza a productos donde no calzan — para el resto, un hover de elevación simple (ver "Hover effects" en los efectos de scroll) es suficiente.

**Nunca uses fotos de stock o de internet para esto — el efecto solo tiene sentido con la foto real del producto del local.**

### Patrón A — Girar como un plato (productos redondos y planos)

Para pizzas, tartas, quiches, o cualquier producto visto desde arriba y circular: permite que el usuario lo gire arrastrando con el mouse o el dedo, rotando la imagen sobre su propio eje (`rotate()` 2D, no una rotación 3D real — con una sola foto no se puede mostrar el "canto" del producto, pero como es plano y redondo el giro sobre el plano se ve completamente natural).

```javascript
function habilitarGiro(elementoId) {
  const el = document.getElementById(elementoId);
  let dragging = false, startAngle = 0, currentRotation = 0, startRotation = 0;

  function angulo(x, y, rect) {
    const cx = rect.left + rect.width / 2;
    const cy = rect.top + rect.height / 2;
    return Math.atan2(y - cy, x - cx) * 180 / Math.PI;
  }

  el.addEventListener('pointerdown', e => {
    dragging = true;
    const rect = el.getBoundingClientRect();
    startAngle = angulo(e.clientX, e.clientY, rect);
    startRotation = currentRotation;
    el.setPointerCapture(e.pointerId);
  });
  el.addEventListener('pointermove', e => {
    if (!dragging) return;
    const rect = el.getBoundingClientRect();
    currentRotation = startRotation + (angulo(e.clientX, e.clientY, rect) - startAngle);
    el.style.transform = `rotate(${currentRotation}deg)`;
  });
  ['pointerup', 'pointercancel'].forEach(ev => el.addEventListener(ev, () => dragging = false));
}
```

Aplícalo al contenedor de la foto (`<img>` o `<div>` con `background-image`), con `touch-action: none` en CSS para que el arrastre funcione bien en móvil y no scrollee la página sin querer.

### Patrón B — Ingredientes anotados estilo pizarrón (productos compuestos/en capas)

Para sándwiches, paninis, hamburguesas, tacos, o cualquier producto donde tenga sentido señalar sus componentes: al pasar el mouse (o tocar, en móvil) sobre la foto, aparecen etiquetas con el nombre de cada ingrediente, en tipografía manuscrita tipo tiza, ubicadas sobre la zona aproximada donde ese ingrediente es visible en la foto.

**Necesitas preguntarle al usuario, para cada foto de este tipo, dónde está cada ingrediente dentro de la imagen** (arriba-izquierda, centro, abajo-derecha, etc.) para posicionar las etiquetas correctamente — no lo adivines si la foto no está en tu contexto.

Tipografía: usa una fuente manuscrita de Google Fonts (`Caveat`, `Kalam`, o `Reenie Beanie` funcionan bien) — o la fuente de acento que ya haya elegido el local, si es coherente con el estilo pizarrón.

```javascript
const ingredientes = [
  { nombre: 'Jamón', top: '8px', left: '8px' },
  { nombre: 'Mozzarella', top: '46px', right: '8px' },
  { nombre: 'Albahaca', bottom: '8px', left: '40px' },
  // ...una entrada por ingrediente, con la posición real dentro de ESA foto
];

function renderEtiquetas(contenedorId, lista) {
  const cont = document.getElementById(contenedorId);
  cont.innerHTML = lista.map(ing => {
    const pos = Object.entries(ing).filter(([k]) => k !== 'nombre')
      .map(([k, v]) => `${k}:${v}`).join(';');
    return `<span class="etiqueta-pizarron" style="position:absolute;${pos}">${ing.nombre}</span>`;
  }).join('');
}
```

```css
.etiqueta-pizarron {
  font-family: 'Caveat', cursive;
  font-size: 1.1rem;
  background: rgba(0,0,0,0.75);
  color: #fff;
  padding: 2px 10px;
  border-radius: 6px;
  opacity: 0;
  transition: opacity .25s;
  pointer-events: none;
}
.foto-producto:hover .etiqueta-pizarron,
.foto-producto.activo .etiqueta-pizarron { opacity: 1; }
```

En móvil, usa un `tap` (toggle de una clase `.activo`) en vez de `hover`, ya que no hay puntero persistente.

---

## Paso 4 — Guardar y abrir

- Guarda como `carta-[nombre-local].html` (kebab-case, sin caracteres especiales).
- Abre automáticamente: `open` (macOS), `start` (Windows), `xdg-open` (Linux).

---

## Paso 5 — Presentar el resultado

Muestra:

1. Nombre del archivo generado
2. Secciones y categorías incluidas
3. **Datos que faltan** — lista exacta de placeholders a rellenar (sobre todo el número de WhatsApp si no lo dio)
4. Cómo sustituir las fotos placeholder, si las hay
5. **Cómo publicarlo**: subir el HTML a un hosting gratuito (Netlify, GitHub Pages, Cloudflare Pages)
6. Si el contador de pedidos está en modo manual, recuérdale que debe actualizarlo él mismo periódicamente
7. Pregunta si quiere ajustar algo (categorías, precios, colores)

No inventes datos, precios, reseñas ni cifras de demanda. No des consejos de venta ni precios sugeridos.
