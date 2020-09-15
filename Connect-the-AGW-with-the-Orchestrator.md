The Network Management System (NMS) can be used as the controller interface for manage all networks and access gateways connections. For this, the UI is the easy way for perform the connection between elements.

**Note:** Consider the following for the example steps:
* Assume that the controller IP is 1.2.3.4 and the user is `controller`
* Assume that the AGW IP is 4.3.2.1 and the user is `magma`

## Copy the certificates
When you deploy the controller, in the folder `~/magma/.cache/test_certs` is generated the certificates for allow the communication between any AGW and the controller. Copy the `rootCA.pem` certificate in the AGW machine and put it in the `/var/opt/magma/certs/` folder.

``` bash
# In the AGW machine
magma@4.3.2.1:~$ sudo sftp controller@1.2.3.4:/home/controller/magma/.cache/test_certs/rootCA.pem /var/opt/magma/certs/.
magma@4.3.2.1:~$ ls -alh /var/opt/magma/certs/ # Verify that the rootCA.pem is in the folder and has a coherent creation date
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
I suppose that, when a new key is generated for the AGW, it's better to delete old gateway certificates.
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
magma@4.3.2.1:~$ sudo service magma@* status # Validate that you have 200 in HTTPv2 messages
```

## Add the AGW using the NMS user interface
When you start all Magma services, the AGW is able to connect with the orchestrator. For perform this task, there are two possible ways: 1) using the API that Magma controller provides in port 9443 or 2) using the NMS interface. This time, I want to talk about the second option. First, access to the UI; you should see something like the next image.

![Initial Interface](https://github.com/caprivm/EVERIS_MAGMA/blob/master/docs/images/magma-doc_Interfaz_incial.PNG?raw=true)

**Note:** Consider that this section is written in 3/09/2020. Any change in Magma NMS UI after this date is not considered.

Next, go to _Networks_ tab and click here. In the new interface, add a network. In this case, I add _everis_network_ like you should see in the figure.

![Networks Tab](https://github.com/caprivm/EVERIS_MAGMA/blob/master/docs/images/magma-doc_Network_Tab.PNG?raw=true)

With the network created, you can go to the _Network Management_ option and, next, go to the network that you created in the previous step. These steps are shown in the following figure.

![Network Management](https://github.com/caprivm/EVERIS_MAGMA/blob/master/docs/images/magma-doc_network_management.png?raw=true)
![Network Created](https://github.com/caprivm/EVERIS_MAGMA/blob/master/docs/images/magma-doc_network_created.png?raw=true)

In the emerged interface, go to the _Equipment_ tab and click. You should see all the Gateways (AGWs) that you add to the current network (_everis_network_). Also, you can see the health of each AGW, latency and another statistics. In the up-right part of the interface, select the _Add New_ option for add a new AGW.

![Add AGW](https://github.com/caprivm/EVERIS_MAGMA/blob/master/docs/images/magma-doc_add_AGW.PNG?raw=true)

You should see a form where needed some AGW information. Please follow all info considering that for Gateway:
* **Gateway Name:** Any.
* **Gateway ID:** Must be unique. I suggest IDs like _agw01_, _agw02_, etc.
* **Hardware UUID:** Go to AGW VM and run `show_gateway_info.py`. 
* **Version:** Leave it empty. The controller must be recognize the version when the AGW Check In Successful.
* **Gateway Description:** Any.

For Aggregation leave it by default.
For Epc:
* **Nat Enabled:** True.
* **IP Block:** Depends on number of eNBs and users. Leave it by default if there are few.
* **DNS Primary:** I suggest `8.8.8.8`
* **DNS Secondary:** I suggest `8.8.4.4`

For RAN leave it all by default.

In Equipment tab you should see the AGW with a Good Health. For example, in this case I add the _lte_everis_ AGW with id _agw02_. You can see that, in NMS interface, this AGW has a good Health.

![AGW Status](https://github.com/caprivm/EVERIS_MAGMA/blob/master/docs/images/magma-doc_agw_status.png?raw=true)

Finally, you can corrobore the connnection status between AGW and Controller in `sudo service magma@* status` command. In the CLI, you should see a `200 response` in logs of `control_proxy` service.

![200 status](https://github.com/caprivm/EVERIS_MAGMA/blob/master/docs/images/magma-doc_200_status.PNG?raw=true)