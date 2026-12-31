# San Andrés de Giles, su convite

Turismo, fiestas, oficios, memoria y lo que nadie anuncia del Partido de San Andrés de Giles (Provincia de Buenos Aires).
Hermana de [«su proceso»](https://surtecto.github.io/linea-historica-giles/) y [«su geosuelo»](https://surtecto.github.io/geosuelo-giles/).

Sitio: https://surtecto.github.io/convite-giles/

- **Mapa**: base satelital, capas que se prenden y se apagan con opacidad propia, buscador y ubicación.
- **Calendario**: se elige uno o varios días, y el momento; propone qué hacer según el día de la semana, el feriado, la estación y la hora del sol,
  lo lleva al mapa y permite armar y compartir una salida.
- **Pestañas**: comer, dormir, crear y trabajar (residencias, coworking, talleres), andar, fiestas (rueda del año), memoria, cultura y fe, oficios, lo que no se anuncia, pueblos y vueltas, economía y fuentes.
- **Cada lugar** dice cómo se accede, de dónde sale el dato y con qué precisión está ubicado.

Sitio estático, sin compilación: `index.html`, `estilo.css`, `app.js`, `lugares.json` (los lugares), `capas.json` (límite, Pagos,
rutas, vías, arroyos y caminos del siglo XIX), `img/` y Leaflet en `vendor/`. Para verlo en la computadora hace falta un servidor
local, por ejemplo `python3 -m http.server`.

## Agregar o corregir un lugar

En `lugares.json`: `id`, `n` nombre, `c` categoría (comer, dormir, crear, andar, fiesta, memoria, cultura, oficio), `s` tipo, `p` pueblo,
`ll` [latitud, longitud] o null, `pr` precisión (osm, gm, air, pat, plan, esq, num, km, apr), `d` texto, `q` dirección, `t` teléfono,
`ig` Instagram, `acc` acceso (abierto, reserva, aviso, exterior, dudoso), `f` fuentes, `raro` 1 si va en «Lo que no se anuncia».
`cu` dice cuándo se puede ir: `h` momentos por día (0 domingo a 6 sábado, `f` feriado; M mañana, D mediodía, T tarde, N noche), `g` certeza
(p publicado, c habitual, n sin horario, l de día, r arreglar antes), `e` meses (0 a 11), `s` 1 si es propio de ese día, `t` texto.
Los `raro` nuevos se suman además a un grupo de `GRR`, en `app.js`.

## Fuentes y licencias

Relevamiento del 30 y 31/12/2026. El detalle está en la pestaña Fuentes. Datos de OpenStreetMap © sus colaboradores (ODbL).
Fotos de estaciones: Wikimedia Commons, con autor y licencia en cada epígrafe. Fotos patrimoniales: Registro del Patrimonio
Cultural de Giles. Dibujo de la mesa, logo e íconos: propios.

## Portada

Montaje de 2026. Fotos reales: mujeres en la plaza, años treinta (Digesto Gilense); peones de Baradero, 1883 (AGN, dominio público); plaza San Martín (archivo J. P. Addesso). Las personas de hoy fueron generadas con IA. `img/plaza-sepia.webp` es el fondo; `img/gente-tinta.webp` es la máscara para la versión clara y `img/gente-luz.webp`, para la oscura.

El calendario es un tablero en CSS 3D, sin bibliotecas: los tarugos son botones y los aros se mueven con la elección o arrastrándolos. Respeta «reducir movimiento» y se maneja con teclado.
