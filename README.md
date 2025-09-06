# Documentación de Estilos y Propiedades

Este proyecto contiene varios archivos HTML que demuestran diferentes técnicas de estilización con CSS, especialmente usando Flexbox y efectos visuales modernos. A continuación se describe detalladamente cada archivo, los estilos utilizados y el funcionamiento de sus propiedades.

## Índice
- [cardblur.html](#cardblurhtml)
- [cardoverlay.html](#cardoverlayhtml)
- [tooltip.html](#tooltiphtml)
- [Uso de FontAwesome](#uso-de-fontawesome)
- [Imágenes](#imágenes)

---

## cardblur.html

### Descripción
Este archivo muestra una tarjeta con efecto de desenfoque (blur) en el fondo, utilizando imágenes y estilos modernos.

### Estilos principales
- **Flexbox:** Se utiliza para centrar la tarjeta en la pantalla y organizar el contenido.
- **Backdrop-filter:** Aplica el efecto de desenfoque al fondo de la tarjeta (`backdrop-filter: blur(10px);`).
- **Border-radius:** Bordes redondeados para suavizar la apariencia.
- **Box-shadow:** Sombra para dar profundidad.
- **Transiciones:** Animaciones suaves al interactuar con la tarjeta.

### Propiedades destacadas
- `display: flex;` y `justify-content: center;` para centrar la tarjeta.
- `backdrop-filter: blur(10px);` para el efecto de desenfoque.
- `border-radius: 20px;` para esquinas redondeadas.
- `box-shadow: 0 4px 30px rgba(0, 0, 0, 0.1);` para sombra.
- `transition: all 0.3s ease;` para animaciones suaves.

### Funcionamiento
La tarjeta se posiciona en el centro de la pantalla. El fondo de la tarjeta se desenfoca, permitiendo que la imagen de fondo se vea difusa. Al pasar el mouse, la tarjeta puede escalar o cambiar de sombra, mostrando interactividad.

---

## cardoverlay.html

### Descripción
Este archivo muestra una tarjeta con un overlay (capa superpuesta) que aparece al interactuar con la tarjeta.

### Estilos principales
- **Overlay:** Capa semitransparente sobre la imagen o contenido.
- **Flexbox:** Para organizar el contenido dentro de la tarjeta y el overlay.
- **Transiciones:** Para mostrar/ocultar el overlay suavemente.

### Propiedades destacadas
- `position: relative;` en la tarjeta y `position: absolute;` en el overlay.
- `background: rgba(0,0,0,0.5);` para el overlay semitransparente.
- `opacity: 0;` y `opacity: 1;` para mostrar/ocultar el overlay.
- `transition: opacity 0.3s ease;` para animación.

### Funcionamiento
El overlay está oculto por defecto. Al pasar el mouse sobre la tarjeta, el overlay aparece suavemente mostrando información adicional o botones de acción.

---

## tooltip.html

### Descripción
Este archivo muestra cómo crear tooltips (cuadros de información emergentes) personalizados con CSS.

### Estilos principales
- **Pseudo-elementos:** Uso de `::after` o `::before` para crear el cuadro del tooltip.
- **Transiciones:** Para mostrar el tooltip suavemente.
- **Posicionamiento absoluto:** Para ubicar el tooltip respecto al elemento padre.

### Propiedades destacadas
- `position: relative;` en el elemento padre y `position: absolute;` en el tooltip.
- `background: #333; color: #fff;` para el estilo del tooltip.
- `padding: 5px 10px; border-radius: 5px;` para la caja del tooltip.
- `opacity: 0;` y `opacity: 1;` para mostrar/ocultar el tooltip.
- `transition: opacity 0.2s ease;` para animación.

### Funcionamiento
Al pasar el mouse sobre el elemento, el tooltip aparece con una animación suave mostrando información adicional. Se puede personalizar la posición (arriba, abajo, izquierda, derecha) según el diseño.

---

## Uso de FontAwesome

### Descripción
El proyecto incluye la librería FontAwesome para agregar iconos vectoriales escalables.

### Archivos relevantes
- `fontawesome/css/` y `fontawesome/js/` contienen los estilos y scripts necesarios.

### Cómo usar
1. Incluye el archivo CSS en el `<head>` de tu HTML:
   ```html
   <link rel="stylesheet" href="fontawesome/css/all.min.css">
   ```
2. Usa los iconos en tu HTML:
   ```html
   <i class="fas fa-user"></i>
   ```

### Propiedades destacadas
- Los iconos se pueden escalar, cambiar de color y animar con CSS.
- Se pueden combinar con Flexbox y otros estilos para alineación y diseño.

---

## Imágenes

Las imágenes se encuentran en la carpeta `img/` y se utilizan como fondos o contenido visual en las tarjetas y overlays.

### Propiedades destacadas
- `object-fit: cover;` para asegurar que la imagen cubra el contenedor sin distorsión.
- `border-radius` para esquinas redondeadas.
- `box-shadow` para profundidad.

---

## Buenas prácticas
- Utiliza Flexbox para layouts responsivos y alineación sencilla.
- Usa transiciones para mejorar la experiencia de usuario.
- Aplica efectos visuales modernos como `backdrop-filter` y overlays para destacar contenido.
- Mantén los estilos organizados y reutilizables.

---

## Créditos
- [FontAwesome](https://fontawesome.com/) para los iconos.
- Imágenes libres de derechos para demostración visual.

---

## Contacto
Para dudas o mejoras, contacta al autor del proyecto.
