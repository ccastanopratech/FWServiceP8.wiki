## Introduction

The core of Lucene Web Service API is primarily based on the "Atom Publishing Protocol":http://bitworking.org/projects/atom/, with a few extensions. We've added the ability to get and set properties of any index or the service itself. For searching, we've based our implementation on the "OpenSearch 1.1":http://opensearch.a9.com/spec/1.1/ protocol. The contents section of an Atom Entry sent to or received from the web service is based on the "XOXO Microformat":http://www.microformats.org/wiki/xoxo. 

| Operaciones        | Descripción           | Tipo  |
| ------------- |:-------------:| -----:|
| BuscadorP8Isagen      | Servicio web de búsqueda parametrizado para la consulta de documentos almacenados en **IBM FileNet P8** desde la solución de **Microsoft SharePoint** con mensajes de respuesta en formato **OpenSearch 1.0/1.1.** | WS REST |
| ServicioSBuscarDocs      | Servicio web diseñado bajo la arquitectura de WS-Rest (Servlets Java), en este podemos consultar los metadatos de una clase documental registrada en FileNet P8 obteniendo como resultado un objeto tipo JSON.      |   WS REST |
| ObtenerContenido | Servicio web diseñado bajo la arquitectura de WS-Rest (Servlets Java)  para la carga de contenido a la plataforma de gestión documental **IBM FileNet P8.**      |    WS REST |
| SubirArchivos | Servicio web diseñado bajo la arquitectura de WS-Rest (Servlets Java)  para la descarga de contenido almacenado en la plataforma de gestión documental **IBM FileNet P8.**      |    WS REST |
