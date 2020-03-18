The UTX2 repo was intended as the client side code for a nvidia jetson to utilize to host juptyer notebook.

This code is automatically pulled and placed in the /opt/zapataai directory on the jetson node by the [initial_setup.sh](https://github.com/FerrelBurn/violent/blob/master/initial_setup.sh) script found in the [violent](https://github.com/FerrelBurn/violent) repo.

The code contained in this repo is responsible for the following things:

1. Posts an HTTP request periodically utilizing python in the (heartbeat.py) script
2. setup docker containers (performed by the [setup-containers.sh](https://github.com/FerrelBurn/utx2/blob/master/setup-containers.sh)



