# Loading co-ops uk data into OntoWiki

This information is obsolete. We now load data directly into Virtuoso. Fort example:
```
bombyx:~/SEA/open-data-and-maps/data/co-ops-uk/2017-06$ make edition=final triplestore
```


***
OBSOLETE:


This section describes how to load the co-ops uk dataset into OntoWiki.

1. Within OntoWiki, click `Knowledge Bases/Edit/Create Knowledge Base`.
1. Enter a title.
1. Select `upload and RDF dump`.
1. Click `Create Knowledge Base`.
1. Click `Choose file`, and choose a file with all RDF triples, e.g. 
   `ise-linked-open-data/data/co-ops-uk/2016-06/generated-data/test/experimental/test/co-ops-uk_all.rdf`
1. Click `Import Data`.

TODO - add details of how to load references using 'linked data wrapper' - or add these things to the one big RDF file.