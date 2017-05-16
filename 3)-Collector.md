## cAdvisor
Actually runs on the machine we want to monitor, sending the results to the influxdb instance running on the collector machine.
  * [GitHub](https://github.com/google/cadvisor/)
  * [Docker](https://hub.docker.com/r/google/cadvisor/)

## InfluxDB
  * [Docker](https://hub.docker.com/_/influxdb/)

By default, InfluxDB and RSP Sinks requires storing data into volumes results.
Volumes are named in the docker-compose as "influxdata" and "resultsdata".
Thus the command are:
     - `docker volume create -d azurefile --name influxdata -o share=influxdata`
     - `docker volume create -d azurefile --name resultsdata -o share=resultsdata`

The volume creation and launch processes are complete automated using a bash script and Python [script](https://github.com/riccardotommasini/rsplab/blob/master/collector/monitor/start.sh).
The script takes two argument corresponding to the names of the volumes to create and link.

      `./start.sh influxdata resultsdata`

   Currently, it is not necessary to manually create the databases for influxDB, since we rely on [appcelerator](https://hub.docker.com/r/appcelerator/influxdb/). However, it is possible to add custom databases with the following commands
    - `docker exec -it influxsrv /bin/bash`
    - `influx`
    - `CREATE DATABASE triplewave`
    - `CREATE DATABASE rspengines`

## RSPSinks
  * [Docker]()