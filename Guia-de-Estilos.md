GUÍA DE ESTILOS

Estilo retro / pixel art. Basada en el diseño de Figma.

## 1. CONCEPTO

GigMatch recomienda conciertos según tus artistas favoritos. La interfaz imita ventanas y botones de un sistema operativo antiguo: bordes duros, sombras sin desenfoque, tipografía pixelada y una paleta de azul grisáceo, crema y guinda.

- Todo con ángulos rectos: sin `border-radius`, salvo el vinilo y el CD.
- Sombras sólidas desplazadas, nunca con blur (`2px 2px 0 var(--dark)`).
- Todo el texto en mayúsculas y con la misma fuente.

## 2. COLORES (Variables de `:root`)

### Base

* **Fondo escritorio (`--bg-desktop`):** `#7aa2b3`
* **Crema (`--crema`):** `#e0cba5` · encabezado y cajas de valor
* **Ficha (`--ficha`):** `#d9d9d9` · fondo de ventanas
* **Barra de título (`--barra`):** `#7b2b3a` · flecha del desplegable

### Acento Guinda

* **Guinda (`--button`):** `#8b1f4d` · botones y título principal
* **Guinda claro (`--button-light`):** `#d98aa5` · bisel claro de los botones
* **Guinda oscuro:** `#4a1230` · fondo de botones de navegación inactivos
* **Bisel sombra:** `#260711` · bordes inferior y derecho de botones
* **Rosa sombra título:** `#f0b3c6` · `text-shadow` del título

### Neutros y Vinilo

* **Negro (`--dark`):** `#111111` · bordes y sombras
* **Blanco (`--light`):** `#ffffff` · texto sobre guinda
* **Rojo disco:** `#c7203e` · etiqueta del vinilo
* **Rojo disco oscuro:** `#8d152b` · anillo interior del vinilo

El texto sobre crema y ficha siempre es **#111**; sobre guinda y barra de título, **#FFF**.

## 3. TIPOGRAFÍA

**Fuente única:** `Press Start 2P` (Google Fonts), con respaldo `monospace`. Siempre en mayúsculas, peso normal.

| Uso | Tamaño | Notas |
| --- | --- | --- |
| Título de página | 22px | Guinda `#8B1F4D`, `letter-spacing: 1px`, sombra rosa `3px 3px 0 #f0b3c6` |
| Nombre de artista / festival | 12px | Dentro de caja crema alta (40px) |
| Barra de título de ventana | 9px | Blanco |
| Valores (fecha, sede) | 8px | Negro |
| Etiquetas, botones, navegación | 7px | `line-height: 1.6` |

## 4. ESPACIADO, BORDES Y SOMBRAS

| Elemento | Valor |
| --- | --- |
| Encabezado | 100px de alto, ancho completo, padding lateral 40px |
| Contenedor de fichas | 950px, centrado |
| Ficha | 590px de ancho, separación entre fichas 22px, desfase alterno (clases `.desp-1` 40px / `.desp-2` 8px) |
| Foto de artista | 110 × 110px |
| Etiqueta de campo | 112px de ancho, centrada; hueco con la caja 10px |
| Hueco entre campos | 14px |
| Bisel de botón | 3px: claro arriba/izquierda, oscuro abajo/derecha |
| Sombra de botones | `2px 2px 0 var(--dark)` (sin blur) |
| Botón presionado (`:active`) | Invierte el bisel, `transform: translate(2px, 2px)`, sin sombra |

## 5. COMPONENTES CLAVE

### Botones de Navegación
* El botón activo cambia su borde exterior a guinda claro (`--button-light`).
* Los botones inactivos tienen fondo guinda oscuro (`#4a1230`) y borde guinda (`--button`).

### Ficha de Concierto (Ventana)
Barra guinda con botón **X**, cuerpo gris, foto + botón a la izquierda, campos con etiqueta y caja crema a la derecha. 
* Los íconos de la interfaz (corazón y mapa) son archivos SVG en línea pixelados en CSS usando `image-rendering: pixelated` y `shape-rendering: crispEdges`.

### Vinilo Decorativo
En las pantallas de conciertos, el contenedor `.seccion-vinilo` mide 540px y se coloca con posición absoluta `right: -270px` para que quede a la mitad, anclado al lado derecho. Va detrás de las fichas de conciertos (`z-index: 1`).

## 6. PANTALLAS (Flujo)

1. **INICIO:** CD iridiscente y botón “INICIAR SESIÓN CON SPOTIFY”.
2. **ARTISTAS:** Título “ARTISTAS PRINCIPALES”, cuadrícula 5 × 2 de fotos con nombre y botón “CONTINUAR”.
3. **UBICACIÓN:** Ventana “DETECTAR UBICACIÓN” con botón ACEPTAR y carpeta con selectores PAÍS y CIUDAD.
4. **TUS ARTISTAS / RECOMENDACIONES:** Encabezado “PRÓXIMOS CONCIERTOS” con barra de navegación, fichas escalonadas y vinilo lateral.
