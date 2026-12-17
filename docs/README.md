# Proyecto semestral — Biblioteca Universitaria: Préstamo a Domicilio · Guía del equipo

Desarrollo de Software V (8400) · Prof. José Peralta B.
Universidad Tecnológica de Panamá, Centro Regional de Veraguas · II Semestre 2026
Equipo 03 · Grupo 4GS122

## Cómo usar esta guía

1. El repositorio del equipo es `2026ii-dsv-proyecto-4gs122-eq03`. El sitio vive en `docs/` y GitHub Pages se publica desde `main` y la carpeta `/docs`.
2. Cada integrante trabaja en **su propia rama** y une su trabajo con un **pull request revisado por otro integrante**. Nadie sube directo a `main`.
3. Trabajen siempre con **Live Server** (o `python -m http.server`): `fetch` no funciona con doble clic (`file://`).
4. Marquen cada casilla cuando esté lista. Todo se debe poder **demostrar en vivo** y **explicar** en la exposición.

## Reparto del equipo

| Archivo | Qué es | Quién |
| --- | --- | --- |
| `menu.html`, `assets/js/menu.js` | Menú escrito una sola vez y cargado con `fetch` | Jesús Arroyo (4GS122-02) |
| `creditos.html`, `assets/css/creditos.css` | Página de créditos (RC1) | Jesús Arroyo (4GS122-02) |
| `assets/js/catalogo.js` | Tabla «Colección General» y fecha del catálogo (RC2) | Isaac Barba (4GS122-03) |
| `assets/js/prestamos.js` | Tabla «Mis préstamos», regla de renovación y aviso (RC3) | Eduardo Barría (4GS122-04) |
| `index.html`, `prestamo.html` | Portada y formulario | Por definir en el equipo |
| `data/catalogo.json`, `data/cuenta.json` | Los datos del sitio | Todos (no cambiar los nombres de propiedad) |

## Las reglas que el código debe aplicar

- El **e.1** se reserva para consulta en sala; para préstamo a domicilio se usan del **e.2** en adelante.
- Un préstamo se renueva **hasta 3 veces**, siempre que el usuario **no tenga adeudos ni multas**.
- Cada renovación amplía la devolución **7 días**.
- La regla va en **una sola función** que decide y devuelve el motivo para no renovar, y se **vuelve a comprobar** antes de modificar los datos.

## Tareas por página

### Todas las páginas (RF02)

- [ ] Misma estructura: `head` con `description` y `title` propios, cabecera con los datos del equipo, menú, pie con `address` y `time`, enlace «Saltar al contenido».
- [ ] Un solo `h1` por página y títulos sin saltos de nivel.
- [ ] CSP en el `head`: `default-src 'self'; img-src 'self'; style-src 'self'; base-uri 'self'; form-action 'self'`.
- [ ] El `<nav id="menu">` conserva **un solo enlace** a `index.html` como menú de respaldo.
- [ ] `menu.js` carga `menu.html` con `fetch`, comprueba `respuesta.ok`, usa `respuesta.text()` y `DOMParser`, y marca la página actual.
- [ ] Scripts con `defer`, sin estilos en línea ni `!important`.

### index.html (RF01)

- [ ] Cuatro secciones: el servicio, qué ejemplares se prestan, cómo se renueva y de dónde salen las reglas.
- [ ] Un `aside` con una recomendación.
- [ ] Citar el reglamento con `blockquote` (atributo `cite`) y el título de la obra en `cite`; enlazarlo como fuente con `rel="noopener noreferrer"`.
- [ ] Usar `dfn` y `abbr` donde corresponda.

### catalogo.html — Colección General (RF03, RF05, RC2)

- [ ] Construir la tabla desde `data/catalogo.json` con `createElement` y `replaceChildren` (sin `innerHTML`).
- [ ] Encabezados de dos niveles (en sala / a domicilio), con `id` en los encabezados y `headers` en las celdas.
- [ ] Marcar como **agotados** los títulos con `disponibles` en 0.
- [ ] Estado «Cargando…» mientras llegan los datos; si falla, mensaje de error con botón **Reintentar**.
- [ ] RC2: bajo el título, «Catálogo actualizado al 6 dic 2026», tomado del campo `actualizado`, dentro de `<time datetime>` y con el mismo formato que las fechas de Mis préstamos.

### catalogo.html — Mis préstamos (RF04, RF05, RC3)

- [ ] Construir la tabla desde `data/cuenta.json`, con el total de préstamos en el `tfoot`.
- [ ] Botón **Renovar** en cada fila, con **un solo manejador** de clic en el `tbody` (delegación de eventos).
- [ ] Función `motivoParaNoRenovar(prestamo)`: devuelve `""` si se puede renovar o el motivo si no.
- [ ] Botón deshabilitado con su motivo enlazado por `aria-describedby`; renovaciones «3 de 3» marcadas.
- [ ] Al renovar: sumar 7 días, volver a dibujar la tabla y avisar.
- [ ] RC3: el aviso muestra la nueva fecha en formato legible (`1 dic 2026`), no `2026-12-01`.
- [ ] Estado de carga y error con **Reintentar**.

### prestamo.html (RF06)

- [ ] Formulario con validación nativa: datos del usuario, título, ejemplar (el e.1 visible pero no seleccionable), fecha de retiro y condiciones.
- [ ] Tipos de entrada adecuados: `email` (solo `@utp.ac.pa`), `date`, `radio`, `checkbox`, `datalist`.
- [ ] Atributos `required`, `pattern`, `min` y `maxlength`.
- [ ] Cada control con `label` y `name`; grupos en `fieldset` con `legend`; ayudas enlazadas con `aria-describedby`.
- [ ] Una columna en el teléfono y dos desde `48em` (Grid); errores con `:user-invalid`.

### creditos.html (RF07, RC1)

- [ ] Sección **Equipo de desarrollo**: un `article` por integrante con nombre en `h3`, código de lista, parte desarrollada y enlace a su perfil o portafolio.
- [ ] Sección **Sobre el proyecto**: asignatura, profesor, semestre, enlaces al repositorio y al sitio, fecha en `time` y lista de tecnologías.
- [ ] Sección **Fuentes y licencias**: el reglamento y la licencia de la fuente.
- [ ] Tarjetas con `repeat(auto-fit, minmax(16rem, 1fr))`, sin `@media`, con variables y modo oscuro.
- [ ] Aparece como página actual en el menú; se agrega editando solo `menu.html`.

## Requisitos de CSS

- [ ] Colores, fuentes y espaciados en variables `:root`, con contraste AA.
- [ ] Modo oscuro con `prefers-color-scheme` que **solo** cambia variables.
- [ ] Fuente propia con `@font-face` (en `assets/fonts/`, con su licencia), sin recursos externos.
- [ ] Mobile First con Flexbox (cabecera y menú) y Grid (portada y formulario).
- [ ] Sin desplazamiento horizontal a 320 px: las tablas se desplazan dentro de su contenedor (`tabindex="0"`, `role="region"`, `aria-labelledby`) y la columna de títulos queda fija.
- [ ] Objetivos táctiles de al menos 24 × 24 px y foco visible en todo el sitio.

## Requisitos de JavaScript y datos

- [ ] Solo `createElement`, `textContent`, `classList`, `dataset` y `replaceChildren`. **Nada de `innerHTML`.**
- [ ] `async/await` con `try/catch`; cada `fetch` comprueba `respuesta.ok` y lanza error si falla (por ejemplo, un 404).
- [ ] Un archivo por responsabilidad (`menu.js`, `catalogo.js`, `prestamos.js`), con nombres claros y comentarios.
- [ ] Una sola copia de `crearFecha()` y `sumarDias()`; no repetir funciones entre archivos.
- [ ] Usar las constantes `MAX_RENOVACIONES` y `DIAS_POR_RENOVACION` en vez de escribir 3 y 7 en el código.
- [ ] Ante cualquier fallo, la página sigue siendo usable: menú de respaldo, mensaje y **Reintentar**.

## Casos de prueba obligatorios

Compruébenlos antes de la exposición y guarden una captura de cada uno.

| # | Caso | Cómo provocarlo | Resultado esperado |
| --- | --- | --- | --- |
| 1 | Carga normal | Abrir el sitio publicado | Menú, catálogo con su fecha y préstamos cargados; consola limpia. |
| 2 | Sin servidor | Abrir `catalogo.html` con doble clic | Menú de respaldo y mensajes de error en las tablas. |
| 3 | Sin menú | Renombrar `menu.html` | Queda el menú de respaldo y la página funciona. |
| 4 | Datos ausentes | Renombrar `catalogo.json` | Error con Reintentar; al restaurar el nombre, carga la tabla. |
| 5 | Límite | Renovar *Clean Code* hasta el límite | «3 de 3», botón deshabilitado con su motivo y aviso con fecha legible. |
| 6 | Multas o adeudos | `"multas": 2.5` o `"adeudos": true` | Ningún préstamo se puede renovar; cada botón explica el motivo. |
| 7 | Formulario | Enviar vacío y con un correo que no sea `@utp.ac.pa` | La validación nativa detiene el envío y marca los campos. |
| 8 | Adaptable | Modo dispositivo a 320 px y modo oscuro | Sin desplazamiento horizontal; todo legible en ambos modos. |

## Calidad y seguridad

- [ ] Las cuatro páginas validan **sin errores** en el validador del W3C.
- [ ] Lighthouse con **90 o más** en accesibilidad en las cuatro páginas.
- [ ] Consola limpia en el uso normal y sin recursos bloqueados por la CSP.
- [ ] Ningún dato personal sensible: los integrantes se identifican con nombre y código de lista, sin cédula.
- [ ] El único enlace externo que abre en otra pestaña lleva `rel="noopener noreferrer"`.

## Trabajo en equipo

- [ ] Cada integrante tiene ramas propias y commits en el historial.
- [ ] Cada pull request lo revisa otro integrante; guarden un comentario de revisión que haya cambiado algo del código.
- [ ] Cada integrante agrega en su portafolio la ficha **Proyecto semestral**, con enlaces al sitio y al repositorio.

## Entregables

- [ ] Sitio publicado en GitHub Pages con sus cuatro páginas funcionando.
- [ ] Este repositorio, con `README.md` y todo dentro de `docs/`.
- [ ] Diapositivas `.pptx` (10 a 14), con poco texto y código corto del repositorio del equipo.
- [ ] ZIP `4GS122_G03.zip` con esta estructura:

```
4GS122_G03.zip
└── 4GS122_G03/
    ├── presentacion/
    │   └── 4GS122_G03_Presentacion.pptx
    └── proyecto/            ← el contenido completo de docs/
        ├── README.md
        ├── index.html  catalogo.html  prestamo.html  creditos.html
        ├── menu.html
        ├── data/
        └── assets/
```

- [ ] Verificar el ZIP: descomprimirlo en una carpeta nueva, abrir `proyecto/` con un servidor local y comprobar que todo funciona igual que en GitHub Pages y sin errores en la consola.
- [ ] Subir el ZIP al formulario del grupo 4GS122: https://bit.ly/dsv-4gs122-proyecto-semestral

## Para la exposición (20 min: 12 exponer, 8 preguntas)

Todos exponen y todos deben entender **todo** el código: el profesor puede preguntar a cualquiera sobre cualquier parte y pedir un cambio pequeño en vivo.

- [ ] El problema y su análisis: qué hace el sitio y qué **no** hace (las renovaciones se pierden al recargar; el formulario valida pero no registra nada, porque GitHub Pages no procesa un POST).
- [ ] Un diagrama propio cliente-servidor: navegador, GitHub Pages, recursos con su URL y peticiones GET con sus códigos de estado.
- [ ] La pestaña Red: peticiones a `catalogo.json`, `cuenta.json` y `menu.html` (verbo, URL, estado y tipo de contenido).
- [ ] La función de renovación leída junto al reglamento, y por qué se comprueba dos veces.
- [ ] Una decisión relevante de HTML5, CSS3 y JavaScript, con su fragmento de código.
- [ ] Los 8 casos de prueba con capturas; al menos 2 en vivo.
- [ ] El reparto del trabajo, los pull requests y un comentario de revisión.
- [ ] Tener abiertos el sitio publicado y Live Server antes de empezar.