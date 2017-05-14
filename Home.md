RSP Lab is a framework for RDF Stream Processing Engine benchmarking. It integrate several RSP Benchmarks and allows to design experiment involving their benchmarks' dataset, streams and queries.

It includes:
* [TripleWave](https://github.com/streamreasoning/triplewave) as a configurable RDF Stream Publishing engine
* Two RSP Engines baselines, i.e. C-SPARQL engine and CQELS. and the RSP Services
* [RSPLib](https://github.com/riccardotommasini/rsplib) a python library for design and running experiment programmatically

It consists of three logic tiers:
* Streamer, i.e. which is responsible to stream out the RDF data
* Consumer, i.e. an RSP engine that can generically consume the RDF Stream
* Collector, i.e. a sink that collects performance measures and query results for the analysis.

RSPLab relies on the following technologies:
* Docker
* Compose
* Node-JS
* Java 
* Python 3+
* iPython Notebook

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