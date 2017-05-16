# Register Mode

# [Citybench](https://github.com/streamreasoning/rsplab/tree/master/streamer/citybench)
Benchmark's data are stored in a relational database, 
annotated in RDF using R2RML mappings.
and streamed using TripleWave.
The current implementation consists of two submodules, the data module:
* [Postgres](https://www.postgresql.org/)
* Sesame 2.7 and Ontop [Installation Guide](https://github.com/ontop/ontop/wiki/Sesame-SPARQL-endpoint-installation)

We suggest deploying Postgress and Sesame together into a single VM.
This is possible running `docker-compose -f data/docker-compose.yml up -d` from the folder /rsplab/streamer/citybench/data
running `make datatier` from the main /rsplab/streamer/citybench/.
or manually running the docker images. Notably, Sesame **MUST** be linked to postgres.

The streaming module uses [TripleWave](https://github.com/streamreasoning/triplewave/tree/rsplab)
to read data from Sesame and publish them on the web.

*TripleWave

# LSBench

* Generator
* Fuseki
* Triplewave
   * Run
   * Start

# Register Mode