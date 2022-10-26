# Proyecto Carpeta
El objetivo de este proyecto es el de crear una forma  de poder sustituir las carpeta y/o cuaderno físicos de manera virtual, teniendo  todo lo necesario en una aplicación simple y sencilla.

# División Del Proyecto
El proyecto se divide en las 3 principales funcionalidades de la aplicación, separando la responsabilidad de cada área, pero no excluye la ayuda mutua en las distintas areas.

## Editor de Texto
### (Matías Rueda):Utiliza el framework de **[Draft.js](https://draftjs.org/)**

### Avances Desarrollados:
Funciones de cambio de texto:
  
 -Negrita
   
-Itálica 
  
 -Underline

### Tareas Por Realizar
Funciones de cambio de texto:
   
-cambiar tamaño de las letras
   
-cambiar tamaño fijo del canvas
   
-función para insertar imágenes

## Editor de Archivos y Css
### (Felipe Román):Utiliza el Framework [Mui React](https://mui.com/material-ui/react-rating/)

### Avances Desarrollados:

-estructura Html

-layout Css

-estructura visual del sistema de archivo

-Colores

### Tareas Por Realizar

-desarrollo Css

-Lector y edición de archivos con electron

## Aplicación de dibujo
### (Felipe Maisonnave):Utiliza el Framework [Rough.js](https://roughjs.com/)

### Documentación:
Herramientas Disponibles: line,rectangle,elipse,eraser y selection(tambien funciona como resize).

CreateElement(id, x1, y1, x2, y2, type):Dibuja un Objeto y devuelve el elemento.

GetTransformedPointToCanvas(x,y):transforma una ubicación en la pantalla en una ubicación del mouse.

UpdateElement(id, x1, y1, x2, y2, type):Reescribe los datos de un elemento.

CursorPointerResize: cambia el estilo del mouse para notificar que es posible cambiar el tamaño.

ResizeCoordinates: devuelve las coordenadas con el tamaño cambiado dependiendo del punto donde se empieza.

Los HandleMouse: se encargan de dar una funcionalidad especifica a los distintos estados del mouse y actuar de formas distintas dependiendo las herramientas.

### Tareas por realizar:
-Resolver el problema del canvas sobre el editor de texto

-herramienta de dibujo freehand

-Colores
