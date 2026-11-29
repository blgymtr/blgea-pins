<p align="center"><img src="assets/icon.svg" width="96" height="96" alt="BLGEA Pins"></p>

[English](README.md) · [Français](README.fr.md) · **Español** · [Deutsch](README.de.md) · [Türkçe](README.tr.md)

# BLGEA Pins

Imágenes de pines para la tienda digital BLGEA. Cada imagen es un pin vertical de 1000x1500 creado con código a partir de las propias imágenes de vista previa del producto. Pinterest las lee desde este repositorio a través de sus URL sin procesar (raw).

Este repositorio contiene solo imágenes. No hay código, datos personales ni claves.

## Por qué existe

Pinterest necesita una URL de imagen pública para cada pin. La tienda BLGEA vende productos digitales y cada producto necesita imágenes promocionales verticales en el formato adecuado. Este repositorio guarda esos pins y los sirve mediante URL en bruto, sin un alojamiento de imágenes aparte.

## Qué hace

- Contiene 96 imágenes de pins en la carpeta `pins/`, todas de 1000x1500 píxeles (vertical 2:3).
- Usa una pareja por producto, llamada `NN-a-...` y `NN-b-...`: la imagen `a` muestra el título del producto y su vista previa, la imagen `b` una línea de beneficio.
- Nombra cada archivo según su producto o mensaje, de modo que el contenido se reconozca por el nombre.
- Sirve los archivos mediante URL en bruto que lee Pinterest.

## Para qué sirve

- Alimentar Pinterest con pins verticales listos para cada producto.
- Tener todas las imágenes promocionales de la tienda en un solo sitio.
- Comprobar qué productos ya tienen pins gracias a los nombres numerados.
- Reutilizar las mismas imágenes en otros formatos verticales.

## Ideas para el futuro

- Añadir un manifiesto (CSV o JSON) que relacione cada pin con su producto, tablero, título y descripción.
- Añadir el script generador, o una nota sobre él, para poder rehacer los pins; las imágenes se describen como hechas con código, pero el código no está en este repositorio.
- La numeración tiene huecos (por ejemplo 04, 06 y 07); una nota podría decir si están sin usar o eliminados.
- Añadir archivos de texto alternativo para accesibilidad y para las descripciones de Pinterest.
- Crear una variante por idioma cuando el producto se venda en varios idiomas.
- Comprimir más los archivos JPEG para reducir el tamaño del repositorio.

## Cómo se ve

![Plancha de nueve pins de BLGEA](docs/images/contact-sheet.png)

*Nueve de los 96 pins: un título de producto arriba, una vista previa del producto y una línea como Instant download BLGEA abajo.*

