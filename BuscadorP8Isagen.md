### GET (opensearchdescription.xml)

Returns an auto-generated OpenSearch Description document for the current index.

### Request

<pre><code>GET /P8HelperWSAPI/opensearchdescription.xml HTTP/1.1
Host: genmdx45.isagen.com.co:9080
</code></pre>

### Response 

<pre><code>HTTP/1.x 200 OK
Content-Type: application/opensearchdescription+xml;charset=utf-8

 <?xml version="1.0" encoding="UTF-8"?>
 <OpenSearchDescription xmlns="http://a9.com/-/spec/opensearch/1.1/">
   <ShortName>Web Search</ShortName>
   <Description>Buscardor de documentos IBM FileNet P8</Description>
   <Tags>Buscador Web</Tags>
   <Contact>soporte@pratechgroup.com</Contact>
   <Url type="application/atom+xml"
        template="http://genmdx45.isagen.com.co/?q={searchTerms}&amp;pw={startPage?}&amp;format=atom"/>
   <Url type="application/rss+xml"
        template="http://genmdx45.isagen.com.co/?q={searchTerms}&amp;pw={startPage?}&amp;format=rss"/>
   <Url type="text/html" 
        template="http://genmdx45.isagen.com.co/?q={searchTerms}&amp;pw={startPage?}"/>
   <LongName>Web Search</LongName>
   <Query role="example" searchTerms="cat" />
   <Developer>PratechGroup Development Team</Developer>
   <Attribution>
     
   </Attribution>
   <SyndicationRight>open</SyndicationRight>
   <AdultContent>false</AdultContent>
   <Language>en-us</Language>
   <OutputEncoding>UTF-8</OutputEncoding>
   <InputEncoding>UTF-8</InputEncoding>
 </OpenSearchDescription>
</code></pre>


