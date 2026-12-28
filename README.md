# XML con SAX

Programa en Java que recorre un XML de libros con SAX: lo lee de principio a fin, sin cargarlo entero en memoria. Es una práctica de Acceso a Datos, de 2.º de DAM (noviembre de 2023).

## Qué hace

Saca dos listados de `Libros.xml`:

- **Completo**: número, año, título y autor de cada libro (`LibrosSAXhandler`).
- **Corto**: solo título y autor (`TitulosSAXhandler`).

## Cómo está hecho

SAX avisa cada vez que empieza una etiqueta, termina o trae texto. Cada listado es una clase que responde a esos avisos, y `AccesoXMLSAX` lee el fichero con una o con la otra.

## Cómo probarlo

Abre la carpeta `Practica 1.5. Abrir y recorrer un XML con SAX` en NetBeans y ejecuta el proyecto. Tal como está, saca el listado corto; para ver el completo, quita el comentario de la otra llamada en `UsaAccesoXMLSAX.java`. Está hecho con Java 17.

## Segunda versión

El mismo ejercicio, con un catálogo en inglés que trae más datos de cada libro, está en [AbrirYRecorrerBooksUnXMLConSAX_JAMR](https://github.com/Juaanmr/AbrirYRecorrerBooksUnXMLConSAX_JAMR).
