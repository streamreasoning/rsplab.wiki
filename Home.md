RSP Lab is a framework for RDF Stream Processing Engine benchmarking. It integrate several RSP Benchmarks and allows to design experiment involving their benchmarks' dataset, streams and queries.

It includes:
* [TripleWave](https://github.com/streamreasoning/triplewave) as a configurable RDF Stream Publishing engine
* Two RSP Engines baselines, i.e. C-SPARQL engine and CQELS. and the RSP Services
* [RSPLib](https://github.com/riccardotommasini/rsplib) a python library for design and running experiment programmatically

It consists of three logic tiers:
* Streamer, i.e. which is responsible to stream out the RDF data
* Consumer, i.e. an RSP engine that can generically consume the RDF Stream
* Collector, i.e. a sink that collects performance measures and query results for the analysis.

# Road Map
## Benchmark Integration
 - [CityBench](https://github.com/CityBench/Benchmark/branches) 
   - [X] Streams 
   - [X] Datasets 
   - [X] Queries 
- [LSBench](https://code.google.com/archive/p/lsbench/wikis) 
   - [X] Streams 
   - [X] Datasets 
   - [X] Queries 
- [SRBench](https://github.com/jpcik/srbench) 
   - [X] Streams 
   - [X] Datasets 
   - [X] Queries 
- [CSRBench](link repo) 
   - ~~Streams~~
   - ~~Datasets~~ 
   - [] Queries 
- [YABench](https://github.com/YABench/yabench) 
   - [] Streams 
   - [] Datasets 
   - [] Queries

## Empirical Studies
- [x] CityBench Eperiments
- [x] LSBench Experiments

## [RSPLib](https://github.com/streamreasoning/rsplib) [![DOI](https://zenodo.org/badge/84084401.svg)](https://zenodo.org/badge/latestdoi/84084401)

- [x] RSP Engine Wrapper
- [x] TripleWave Wrapper
- RSP Sinks
   - [X] Filesystem (Azure, S3)
   - [] Zenodo
   - SPARQL Endpoint
## RSP-QL Syntax
   - [] Parser
   - C-SPARQL Translator
   - CQELS Translator
## Workflow Manager
   - EARL Adoption
   - Workflow Design