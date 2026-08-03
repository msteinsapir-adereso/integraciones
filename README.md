# Sección "Integraciones" · 3 propuestas

Rediseño de la sección de integraciones del landing de Adereso. Tres direcciones
en un solo archivo, con un switcher arriba para compararlas.

Abre [`integraciones-3-variantes.html`](integraciones-3-variantes.html) en el
navegador. No necesita build ni servidor.

## Por qué se rehizo

La sección original mezclaba dos taxonomías distintas con el mismo tratamiento
visual: los sistemas externos que conectas y los canales que ya viven dentro de
Adereso. Sumado a eso, insinuaba un diagrama de hub que nunca cerraba, todas las
tarjetas pesaban igual y los logos iban en gris, que es justo lo contrario de lo
que una sección de integraciones necesita. El problema de fondo: era un muro de
logos sin verbo, no decía qué pasa cuando conectas cada sistema.

## Las tres variantes

**A · Hub orbital.** Adereso al centro, anillo interior con los canales, anillo
exterior con los sistemas. Al apuntar un nodo, el núcleo dice qué se sincroniza.
Bajo 920px cae a una grilla agrupada.

**B · Editorial en dos tiempos.** Separa las dos taxonomías en bloques con
tratamiento visual distinto. Cada sistema muestra qué se sincroniza y en qué
dirección. Sin JavaScript.

**C · Flujo.** Canales, Adereso, sistemas, leído de izquierda a derecha. Al
apuntar un elemento se ilumina su ruta y el núcleo explica qué pasa. En mobile
el flujo se vuelve vertical.

## Cómo integrarlo

Cada variante es autocontenida: copias su `<section>` y el bloque de CSS
correspondiente. Usa los tokens de marca que ya existen en el landing
(`--accent: #FFD540`, Outfit, Work Sans, JetBrains Mono, escala de radios
bloqueada), así que es CSS plano y drop-in.

El bloque `SHELL DE COMPARACIÓN` del CSS y la barra de tabs del HTML son solo
para comparar. No forman parte de lo entregable.

## Pendientes antes de publicar

- **Isotipo.** Las tres usan un placeholder marcado con `TODO`. Falta el SVG real.
- **Logo de Salesforce.** Simple Icons retiró ese logo del set, va un icono de
  nube neutro. Falta el SVG oficial.
- **Copy de sincronización.** Los textos de qué se sincroniza en cada sistema
  son supuestos razonables, no están verificados contra el producto. Revisar
  antes de publicar: es justamente el contenido que le da valor a la sección.

## Fuentes externas

Las fuentes vienen de Google Fonts, los iconos de
[Phosphor](https://phosphoricons.com/) vía unpkg y los logos de marca de
[Simple Icons](https://simpleicons.org/) vía CDN. Para producción conviene
self-hostear las fuentes y los logos.
