Welcome to the butterfly-effect-stocks wiki!

# Create Environment

# Rancher - Master

Create the virtual machine for the Rancher master:

`docker-machine create -d virtualbox --virtualbox-boot2docker-url https://releases.rancher.com/os/latest/rancheros.iso rancher-master`

## Install the rancher master using Docker

`docker-machine ssh rancher-master`

`sudo docker run -d --restart=unless-stopped -p 80:8080 rancher/server`

# Rancher - Nodes

Create at least 3 nodes:

`docker-machine create -d virtualbox --virtualbox-boot2docker-url https://releases.rancher.com/os/latest/rancheros.iso bf-node-01`

`docker-machine create -d virtualbox --virtualbox-boot2docker-url https://releases.rancher.com/os/latest/rancheros.iso bf-node-02`

`docker-machine create -d virtualbox --virtualbox-boot2docker-url https://releases.rancher.com/os/latest/rancheros.iso bf-node-03`

`docker-machine create -d virtualbox --virtualbox-boot2docker-url https://releases.rancher.com/os/latest/rancheros.iso bf-node-04`