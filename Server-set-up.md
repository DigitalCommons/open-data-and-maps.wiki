# Server Set-up

This page describes the set-up of the server used to publish LOD objects by ISE.

The server is located at `data.solidarityeconomics.org`. 

| Path | Description |
| --------- | ----------- |
| `/experimental/` | Place for experimentation. Useful for experimenting with URI implementations, where no persistence or reliability us implied |
| `/sse/id/` | The path to persistent URIs for objects in the Social and Solidarity Economy. |
| `/sse/doc/` | HTML and RDF/XML documents. URIs will be directed here via 303 redirection and content-negotiation. |