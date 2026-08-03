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

## El sistema visual

El registro busca el nivel de Linear, y eso se consigue quitando, no agregando.
Las decisiones que lo definen:

- **Los bordes son blanco translúcido**, no un gris sólido. Un `#26262B` dibuja
  una caja; un `rgba(255,255,255,.07)` reacciona a lo que tiene debajo. Es el
  cambio que más mueve la aguja.
- **Los logos van monocromos** al 72% y solo toman color al apuntarlos. Se
  pierde medio segundo de reconocimiento y se gana todo el registro.
- **Un solo radio, 10px.** Nada de pill en elementos que no son interactivos.
- **El amarillo de marca sale de la decoración** y queda solo como señal de
  estado activo, una vez.
- **Los logos se normalizan ópticamente** en un slot fijo de 40x21, así los
  wordmark no se reducen a un guion y la columna de nombres arranca siempre en
  la misma x.
- **Motion de 170ms y 6px** de desplazamiento. La motion premium se siente, no
  se ve.
- **Los grises pasan WCAG AA** para texto chico sobre el fondo. Bajarlos más se
  ve bien en un mockup y deja media sección ilegible en un monitor real.

## Las tres variantes

**A · El bus.** Diagrama ortogonal sobre una grilla estricta de 7 columnas. Los
canales bajan al bus, los sistemas salen de él, Adereso va montado encima. Al
apuntar un nodo se ilumina su trazo y la placa dice qué se sincroniza, en una
ranura de altura fija para que nada salte.

Bajo 860px el diagrama no desaparece: **rota 90 grados**. La espina pasa a
vertical, los nodos cuelgan de ella con una derivación horizontal y la placa se
monta sobre la traza. Como en retrato no hay hover, el detalle de cada nodo baja
del centro a la línea de cada elemento: la divulgación progresiva se invierte,
el desktop revela y el móvil muestra.

**B · Editorial en dos tiempos.** Separa las dos taxonomías en bloques con
tratamiento distinto: los canales en una banda delimitada por hairlines, los
sistemas agrupados con border-top. La única sin JavaScript y la que más contexto
entrega en prosa.

**C · El registro.** Cero contenedores. Los canales son una tira densa y los
sistemas son filas separadas por hairlines, con los campos que se sincronizan a
la vista sin necesidad de interactuar. La más escaneable y la que menos chrome
tiene por unidad de información.

## Cómo integrarlo

Cada variante es autocontenida: copias su `<section>` y el bloque de CSS
correspondiente, más el bloque `SISTEMA` con los tokens.

El bloque `SHELL DE COMPARACIÓN` del CSS y la barra de tabs del HTML son solo
para comparar. No forman parte de lo entregable.

## Pendientes antes de publicar

- **Logotipo.** Las tres usan un placeholder de texto marcado con `TODO`. Falta
  el SVG real.
- **Logo de Salesforce.** Simple Icons retiró ese logo del set, va un icono de
  nube neutro. Falta el SVG oficial.
- **Copy de sincronización.** Los textos de qué se sincroniza en cada sistema
  son supuestos razonables, no están verificados contra el producto. Revisar
  antes de publicar: es justamente el contenido que le da valor a la sección.

## Fuentes externas

Las fuentes vienen de Google Fonts, los iconos de
[Phosphor Light](https://phosphoricons.com/) vía unpkg y los logos de marca de
[Simple Icons](https://simpleicons.org/) vía CDN. Para producción conviene
self-hostear las fuentes y los logos.
