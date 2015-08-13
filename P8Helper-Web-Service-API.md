## Introduction

The core of Lucene Web Service API is primarily based on the "Atom Publishing Protocol":http://bitworking.org/projects/atom/, with a few extensions. We've added the ability to get and set properties of any index or the service itself. For searching, we've based our implementation on the "OpenSearch 1.1":http://opensearch.a9.com/spec/1.1/ protocol. The contents section of an Atom Entry sent to or received from the web service is based on the "XOXO Microformat":http://www.microformats.org/wiki/xoxo. 

## Summary

|_. Resource |_. Method |_. Description |_. Client Content |_. Server Content |
| [[Service API]] | GET | Retrieves a list of indices | | AtomPP introspection document |
| [[Service API]] | POST | Create an index | Atom Entry |  |
| [[Service.Properties API]] | GET | Retrieves the list of properties for the service |  | Atom Entry |
| [[Service.Properties API]] | POST | Adds/updates individual properties | Atom Entry |  |
| [[Service.Properties API]] | PUT | Updates the entire list of properties | Atom Entry |  |
| [[Index API]] | GET | Most recent modified documents |  | Atom Feed |
| [[Index Search API]] | GET __(with ?query)__ | Searches the index |  | Atom Feed |
| [[Index API]] | DELETE | Deletes an index |  |  |
| [[Index API]] | POST | Create a document | Atom Entry |  |
| [[Index.Properties API]] | GET | Retrieves the list of properties for the index |  | Atom Entry |
| [[Index.Properties API]] | POST | Adds/updates individual properties | Atom Entry |  |
| [[Index.Properties API]] | PUT | Updates the entire list of properties | Atom Entry |  |
| OpenSearch Description ([[Index Search API]]) | GET | Gets the OpenSearch Description document |  | OSD Document |
| [[Document API]] | GET | Gets a document from the index |  | Atom Entry |
| [[Document API]] | PUT | Updates a document | Atom Entry |  |
| [[Document API]] | DELETE | Deletes a document |  |  |

## Notes

* [[HTTP Verbs]]

* [[Exception Handling]]

* [[Multi-Index Operations]]

* [[Multi-Document Operations]]

* [[XOXO Usage]]

## Resources


* [[Service API]]

* [[Service.Properties API]]

* [[Index API]]

* [[Index.Properties API]]

* [[Index Search API]]

* [[Document API]]
