# Visual Regression Testing

Realizamos los tests con la herramienta resembleJS (solamente con una como lo dijo Camilo Escobar en el slack).

## Pros

1. Sencilla: es una herramienta que expone una interfaz simple para lo que se quiere hacer, la comparación de dos imágenes, y retorna lo necesario para hacer el procesamiento propio.
1. Documentación: en el README del proyecto se encontraba claramente como hacerla funcionar, y en que se basa para hacer sus comparaciones.
1. Probada, es una herramienta usada por muchas personas como se evidencia en Github, por lo cual está bastante pulida y no se encuentran *rough edges* cuando se usa.

## Contra

1. Rendimiento: puede ser un poco lenta al momento de comparara las imágenes, sin embargo para nuestro caso de uso que no requiere baja latencia no es problemático.

