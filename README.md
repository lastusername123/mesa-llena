# Mesa Llena

Planificador de comidas y mercado semanal para Táchira, Venezuela. La persona responde un cuestionario corto y recibe un menú, sus recetas y la lista de compras, con precios en COP, USD y Bs.

Versión publicada: https://claude.ai/artifact/9ueS9C4BpMmLuyRfUBjWZx

## Cómo abrirla

Abre `index.html` en el navegador. Toda la app está en ese archivo y no hay que instalar ni compilar nada. Necesita internet para cargar la tipografía (Google Fonts) y el generador de códigos QR (cdnjs).

## Precios

Los precios del supermercado, las ofertas, los productos agotados y las tasas de cambio están en el bloque `<script type="application/json" id="ml-cfg">` de `index.html`. Cuando ese bloque está vacío, la app usa sus precios de referencia, que son estimados.

## Panel del supermercado

El panel para editar y publicar precios solo funciona en la versión de claude.ai, con una cuenta que tenga permiso de edición. En una copia alojada en otro sitio no aparece: allí los precios se cambian editando `ml-cfg`.

Lo que se publica desde el panel no llega a este repositorio. Antes de volver a publicar `index.html` en claude.ai, copia el `ml-cfg` de la versión publicada para no borrar los precios vigentes.
