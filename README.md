# Marea Alta · Página web para restaurante (demo)

Sitio web de una cevichería con carta por categorías y pedido por WhatsApp.

> **Proyecto demo de portafolio.** El restaurante, los precios, la dirección y los horarios son ficticios, y el botón de pedido muestra un aviso en lugar de abrir WhatsApp.

Hecho con HTML, CSS y JavaScript puros, sin frameworks ni dependencias.

**[Ver demo en vivo](https://gabrielcaicedo94.github.io/restaurante-demo/)**

## Funciones

- **Carta con pestañas** (ceviches, platos fuertes y bebidas) generada desde un arreglo de datos.
- **Pedido en vivo:** botones de más y menos en cada plato, con total actualizado al instante.
- **Mensaje de WhatsApp armado automáticamente** con el pedido, el total y el nombre del cliente.
- **Barra fija en celular** con el resumen del pedido.
- **Horarios con el día actual resaltado.**
- **Diseño responsivo** desde 375 px hasta escritorio.
- **Accesibilidad:** foco visible, etiquetas en los botones y diálogo que se cierra con Escape.

## Cómo verla

Abre `index.html` en el navegador. No necesita instalación.

## Adaptarla a un negocio real

Todo está en `index.html`, dentro del bloque `<script>`:

- **Carta y precios:** arreglos `CATS` y `MENU`.
- **Horarios:** arreglo `H`.
- **WhatsApp:** reemplaza el aviso de demo por un enlace `wa.me` con el mensaje codificado.

## Autor

[Gabriel Caicedo](https://github.com/GabrielCaicedo94)
