### GET (opensearchdescription.xml)

Returns an auto-generated OpenSearch Description document for the current index.

### Request

<code>GET /P8HelperWSAPI/opensearchdescription.xml HTTP/1.1
Host: genmdx45.isagen.com.co:9080
</code>

### Response 

<code>HTTP/1.x 200 OK
Content-Type: application/opensearchdescription+xml;charset=utf-8
</code>

` <?xml version="1.0" encoding="UTF-8"?>`
 `<OpenSearchDescription xmlns="http://a9.com/-/spec/opensearch/1.1/">`
   `<ShortName>Web Search</ShortName>`
   `<Description>Buscardor de documentos IBM FileNet P8</Description>`
   `<Tags>Buscador Web</Tags>`
   `<Contact>soporte@pratechgroup.com</Contact>`
   `<Url type="application/atom+xml"`
        `template="http://genmdx45.isagen.com.co/?q={searchTerms}&amp;pw={startPage?}&amp;format=atom"/>`
   `<Url type="application/rss+xml"`
        `template="http://genmdx45.isagen.com.co/?q={searchTerms}&amp;pw={startPage?}&amp;format=rss"/>`
   `<Url type="text/html" `
        `template="http://genmdx45.isagen.com.co/?q={searchTerms}&amp;pw={startPage?}"/>`
   `<LongName>Web Search</LongName>`
   `<Query role="example" searchTerms="cat" />`
   `<Developer>PratechGroup Development Team</Developer>`
   `<Attribution>``</Attribution>`
   `<SyndicationRight>open</SyndicationRight>`
   `<AdultContent>false</AdultContent>`
   `<Language>en-us</Language>`
   `<OutputEncoding>UTF-8</OutputEncoding>`
   `<InputEncoding>UTF-8</InputEncoding>`
 `</OpenSearchDescription>`


## GET (with ?query) 

### Request 

<pre><code>GET /lucene/test/?query=test HTTP/1.1
Host: localhost:8080
</code></pre>

#### Basic Query String Arguments

| Parametros        | Descripción |
| ------------- |:-------------:| -----:|
| q      | Texto de consulta |
| format | Formato de respuesta del servicio, las opciones pueden ser json(default), rss, atom.|


#### Other Query String Arguments

| Parametros        | Descripción |
| ------------- |:-------------:| -----:|
| pw      | Pagina de consulta      |
| count      | Cantidad de resultador por pagina |

### Response 
