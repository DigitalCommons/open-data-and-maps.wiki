# Experimenting with Co-ops UK data

The Co-ops UK open dataset is being used to experiment with the creation of linked open data. 

## Creating the data

Clone the repository and change directory:

    $ git clone https://github.com/p6data-coop/ise-linked-open-data.git
    $ cd ise-linked-open-data/data/co-ops-uk/2015-06

This directory contains three files of interest:

- `Makefile` - issues commands to fulfil particular goals (e.g. `make deploy`).
- `Cooperative_Economy_Open_Dataset_2015_06.csv` - the Co-ops UK open dataset.
- `generate-triples.rb` - ruby script to convert the above CSV into RDF, Turtle and HTML.

The Makefile is configureable, by passing parameters to [override make variables](https://www.gnu.org/software/make/manual/html_node/Overriding.html#Overriding) in the usual way. 

To generate the RDF, Turtle and HTML files from the CSV dataset:

    $ make generate-data

To deploy the data to the server (pay particular attention to the variable in the `Makefile` to configure the server and directory paths):

    $ make deploy

