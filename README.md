# Perfil personal de desarrollo · Jazmín Calderón

Proyecto de la **Semana 1** de la Academia Iquiti: *Perfil personal de desarrollo*.

Una página que presenta a **Jazmín Calderón**, psicóloga y creadora de tecnología en Mérida, Yucatán (IO PSY), explica su meta de aprendizaje, muestra una lista pequeña de proyectos y lleva claramente a su [perfil de GitHub](https://github.com/iopsyc).

**Sitio publicado (HTTPS):** https://iopsyc.github.io/iquiti-s01-perfil-personal/

## Contenido de la página

- Enlace **«Saltar al contenido»**, visible al navegar con teclado.
- `header` con la marca y un `nav` con enlaces a cada sección.
- `main` con cuatro `section`: portada, *Sobre mí* (con tres `article`), *Mi meta* y *Proyectos* (con tres `article`), más una sección de llamada a GitHub.
- `footer` con el enlace al perfil de GitHub y «Volver arriba».
- Un solo `h1` y jerarquía de encabezados sin saltos (`h1` → `h2` → `h3`).
- Imagen ilustrativa en SVG con texto alternativo descriptivo.

## Tecnologías

HTML5 semántico y CSS3 (Grid, Flexbox, `clamp()` para tipografía fluida, consultas de medios). Sin dependencias ni JavaScript.

## Instalación y uso local

No requiere instalación ni compilación.

```bash
git clone https://github.com/iopsyc/iquiti-s01-perfil-personal.git
cd iquiti-s01-perfil-personal
```

Después abre `index.html` en el navegador (doble clic) o levanta un servidor local:

```bash
python3 -m http.server 8000
# visita http://localhost:8000
```

## Estructura

```
.
├── index.html
├── styles.css
├── img/
│   └── monograma.svg
└── README.md
```

## Validación y pruebas realizadas

| Prueba | Cómo se hizo | Resultado |
|---|---|---|
| Validación de HTML | `html-validate` sobre `index.html` | Sin errores |
| Estructura semántica | Revisión de `header`, `nav`, `main`, `section`, `article`, `footer` | Presentes y anidados correctamente |
| Jerarquía de encabezados | Revisión del árbol de encabezados | Un `h1`; `h2` por sección; `h3` en tarjetas |
| Texto alternativo | Revisión de la imagen | `alt` descriptivo; monograma decorativo de la marca con `aria-hidden` |
| Teclado | Recorrido completo con `Tab` y activación con `Enter` | Orden lógico: saltar al contenido → marca → navegación → botones → pie. Todos los enlaces reciben foco |
| Enlace para saltar | `Tab` al cargar y `Enter` | Aparece y mueve el foco al contenido principal |
| Foco visible | Revisión de `:focus-visible` | Contorno azul de 3 px en todos los enlaces |
| Contraste | Cálculo de relación de contraste WCAG | Texto principal 13.8:1; texto secundario 7.9:1; enlaces 6.9:1; botón principal (blanco sobre terracota) 5.0:1. Todo cumple AA |
| Responsivo | Capturas a 375 px, 768 px y 1280 px | Una columna en móvil; portada y tarjetas en varias columnas desde 720 px. Sin desbordamiento horizontal |
| Consola | Carga en Chrome | Sin errores |
| Enlaces | Revisión de anclas internas y del enlace a GitHub | Todas las anclas apuntan a secciones existentes; GitHub abre el perfil correcto |
| Movimiento reducido | `prefers-reduced-motion` | Desactiva el desplazamiento suave |
| Alto contraste | `forced-colors` | Bordes y foco visibles |

### Casos límite revisados

- Pantalla muy angosta (320 px): el contenido se reacomoda sin recorte.
- Texto ampliado al 200 %: la página sigue siendo legible y navegable.
- Sin CSS (hoja de estilos no cargada): el contenido conserva orden y significado gracias al HTML semántico.

## Reflexión de aprendizaje

- **Decisiones:** usar HTML semántico antes que estilos, porque da estructura a lectores de pantalla y mantiene la página comprensible incluso sin CSS. Elegí una paleta cálida y tipografía serif para los títulos, con un estilo editorial.
- **Tradeoffs:** no usé JavaScript ni fuentes externas para que la página cargue rápido y no dependa de terceros; a cambio, la tipografía depende de las fuentes del sistema.
- **Un reto:** lograr que la navegación y la portada se vean bien tanto en un teléfono como en escritorio sin usar anchos fijos.
- **Siguiente mejora:** enlazar cada tarjeta de proyecto con su sitio publicado cuando estén disponibles y agregar una versión en modo oscuro.

## Privacidad

La página no incluye datos personales sensibles ni credenciales. Solo muestra nombre profesional, profesión, ciudad y el perfil público de GitHub.

## Créditos

Diseño, código e ilustración SVG propios. Proyecto de aprendizaje de la Academia Iquiti.
