The UTX2 repo was intended as the client side code for a nvidia jetson to utilize to host juptyer notebook.

This code is automatically pulled and placed in the /opt/zapataai directory on the jetson node by the [initial_setup.sh](https://github.com/FerrelBurn/violent/blob/master/initial_setup.sh) script found in the [violent](https://github.com/FerrelBurn/violent) repo.

The code contained in this repo is responsible for the following things:

1. Posts an HTTP request periodically utilizing python in the (heartbeat.py) script
2. setup docker containers (performed by the [setup-containers.sh](https://github.com/FerrelBurn/utx2/blob/master/setup-containers.sh)

## Utilization
* Zip or copy the following to the jetson node of your choice: [initial_setup.sh](https://github.com/FerrelBurn/violent/blob/master/initial_setup.sh), [refresh.sh](https://github.com/FerrelBurn/violent/blob/master/refresh.sh), [startup.sh](https://github.com/FerrelBurn/violent/blob/master/startup.sh), [heartbeat.service](https://github.com/FerrelBurn/violent/blob/master/heartbeat.service)

* If it is a new instal, execute the initial_setup.sh
* If the /opt/zapataai directory already exists, execute refresh.sh

Wait for the script to complete, it may take quite a while depending on network speeds as this downloads all require docker images, builds the images, downloads python repositorys, installs the service on the OS.

## How it works
The linux service named heartbeat executes the startup.sh script that will be present in the /opt directory once the refresh.sh or initial_setup.sh have been completed. The startup.sh script is responsible for executing the /opt/zapataai/setup-containers.sh script on reboot of the node. 
The heartbeat.py file does an HTTP POST request to the IP address specified in the heartbeat.py file with the variable named "rest_ip". It will post it's IP address, and the token for the jupyter instance that is running in the docker container.
***


## Troubleshooting
###  Node isn't reporting in to the REST webapp
you can check to see if the heartbeat process is running a couple of different ways.
`ps -aef | grep heart`
you should see an instance that is using the heartbeat.py if it is working
`service heartbeat status`
should show the status as active
If you see the process is running, but the node isn't reporting in, try restarting the process using:
`sudo service heartbeat restart`





