The Network Management System (NMS) can be used as the controller interface for manage all networks and access gateways connections. For this, the UI is the easy way for perform the connection between elements.

**Note:** Consider the following for the example steps:
* Assume that the controller IP is 1.2.3.4 and the user is `controller`
* Assume that the AGW IP is 4.3.2.1 and the user is `magma`

## Copy the certificates
When you deploy the controller, in the folder `~/magma/.cache/test_certs` is generated the certificates for allow the communication between any AGW and the controller. Copy the `rootCA.pem` certificate in the AGW machine and put it in the `/var/opt/magma/certs/` folder.

``` bash
# In the AGW machine
magma@4.3.2.1:~$ sudo sftp controller@1.2.3.4:/home/controller/magma/.cache/test_certs/rootCA.pem /var/opt/magma/certs/.
magma@4.3.2.1:~$ ls -alh /var/opt/magma/certs/ # Verify that the rootCA.pem is in the folder.
```

## Modify the `/etc/hosts` file
``` bash
# In the AGW machine
magma@4.3.2.1:~$ sudo nano /etc/hosts
# Add these lines (consider the controller IP)
1.2.3.4 controller.magma.test
1.2.3.4 bootstrapper-controller.magma.test
1.2.3.4 fluentd.magma.test
```

## Generate a new key for the AGW
This step is introduced because if you try before to connect the AGW, the controller saves the Hardware-UUID and the Challenge Key in a local database that prevents after a connection of an AGW with the same combination. For this reason, I suggest generate a new key and then, perform the connection.
``` bash
# In the AGW machine
magma@4.3.2.1:~$ sudo snowflake --force-new-key
magma@4.3.2.1:~$ cd && show_gateway_info.py # Validate the new key
```

## Delete old `gateway` certificates and restart services
I suposse that, when a new key is generated for the AGW, it's better to delete old gateway certificates.
``` bash
# In the AGW machine
magma@4.3.2.1:~$ sudo rm /var/opt/magma/certs/gateway*
magma@4.3.2.1:~$ ls -alh /var/opt/magma/certs/ # Validate that old gateway certificates was delete
```
Next, restart all Magma services:
``` bash
# In the AGW machine
magma@4.3.2.1:~$ sudo service magma@* stop
magma@4.3.2.1:~$ sudo service magma@magmad restart
```

## Add the AGW using the NMS user interface

