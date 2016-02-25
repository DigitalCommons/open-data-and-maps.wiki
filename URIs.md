# URIs

To publish linked open data, we must mint URIs. This page describes the way this is done for the data published by the Institute for Solidarity Economics.
We will be following the suggestions for [Creating URIs](https://data.gov.uk/resources/uris) made by data.gov.uk.

## Domain

ISE will publish URIs in the domain `data.solidarityeconomics.org`.

## Types of published object

At the time of writing, there is only one type of object for which we want to publish a URI: it is an initiative within the Social and Solidarity Economy.
We will use the string `sse` to identify SSE initiatives.
However, we might want to publish URIs for some completely different type of thing in the future.

## Separate URIs for real-world things and for documents
| URI | Description |
| --- | --- |
| `http://data.solidarityeconomics.org/id/sse/1536` | URI of real world thing |
| `http://data.solidarityeconomics.org/doc/sse/1536` | URI of document to represent it |

In both cases, content-negotiation will be used to respond to the request for one of the above URIs with a document that may be named, for example `sse/1535.html` or `sse/1536.rdf`.

## URI persistence

See [Cool URIs don't change](https://www.w3.org/Provider/Style/URI.html) by Tim Berners-Lee.

### Discussion

Consider the following scenario:
We take the Co-ops UK open data set, and create linked data representations of some of the Co-ops listed therein, because we want to publish data about them as SSE initiatives.
We will use a program to convert from `.csv.` to `.rdf`, to extract the information we want.
In the course of doing so, we must associate each co-op with one of our sse URIs.
Now suppose we perform the same conversion task next year, to bring our data up to date. 
We must ensure that the URI that we have assigned to a particular co-op does not change.

Now suppose that a further year later Co-ops UK starts publishing its dataset as linked open data, and that there is no longer a need for us to convert it. 
We must still maintain the persistence of our URIs. If we do not do this, then we will break links that other people have made to our data. 