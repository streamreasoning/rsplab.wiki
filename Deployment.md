## General Passages
- Cloning the repository
   - SSH
- Install and expose Docker rest APIs
  - Pulling images from Streamreasoning
- Expose Docker Internal Rest Interface (For Remote Deployment)
  - [Opening VM Port](https://www.ivankrizsan.se/2016/05/18/enabling-docker-remote-api-on-ubuntu-16-04/) **AAA: Insecure!**
  - [Using Sherpa](https://hub.docker.com/r/djenriquez/sherpa/) **Recommended**

## Azure

- Create Virtual Machines With Docker Extensions
   - [Web Interface Guide](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/classic/portal-use-docker)
   - [Command Line](https://docs.microsoft.com/en-us/azure/virtual-machines/scripts/virtual-machines-linux-cli-sample-create-docker-host)
   - [Dockerized CLI](https://hub.docker.com/r/microsoft/azure-cli/)
   - [Docker-Machine](https://docs.docker.com/machine/drivers/azure/#options)
- Enable Azure file storage and Blobs
  - Install Azure Docker Volume Driver following this [guide](https://github.com/riccardotommasini/azurefile-dockervolumedriver)
  - Create the volumes with the command:
     `docker volume create -d azurefile --name <name> -o share=<Name on Azure File Storage>`
    Where, **-d** specifies the drvier azurefile; **--name** is the option used to give the required name; **-o share** is the option to specify the name on the shared file storage provided by azure
  
## AWS
- Create Virtual Machine
- Modify the /etc/hosts
- S3 Storage