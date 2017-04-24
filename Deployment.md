## Azure

- Cloning the repository
   - SSH
- Install and expose Docker rest APIs
  - Pulling images from Streamreasoning
- Azure file storage and blobs
  - Install Azure Docker Volume Driver following this [guide](https://github.com/riccardotommasini/azurefile-dockervolumedriver)
  - Create the volumes with the command:
     `docker volume create -d azurefile --name <name> -o share=<Name on Azure File Storage>`
    Where, **-d** specifies the drvier azurefile; **--name** is the option used to give the required name; **-o share** is the option to specify the name on the shared file storage provided by azure
    
     By default the required volumes store the data for InfluxDB and those coming from the query results. They are named in the docker-compose as "influxdata" and "resultsdata".
Thus the command are:
     - `docker volume create -d azurefile --name influxdata -o share=influxdata`
     - `docker volume create -d azurefile --name resultsdata -o share=resultsdata`

   Currently, it is necessary to manually create the databases in influxDB
    - `docker exec -it influxsrv /bin/bash`
    - `influx`
    - `CREATE DATABASE triplewave`
    - `CREATE DATABASE rspengines`
## AWS

- Cloning the repository
  - SSH

- Install and expose Docker rest APIs
- Azure file storage and blobs

## Monitoring

- Cadvisor