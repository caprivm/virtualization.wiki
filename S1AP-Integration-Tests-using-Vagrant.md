Actually, Facebook Magma provides some tests for the S1AP interface running scripts based on 3 virtual machines. The tests are based on S1AP procedures and uplink/downlink traffic through AGW.

**Note:** These tests assumes that you follow the [AGW installation using Vagrant](https://github.com/caprivm/EVERIS_MAGMA/wiki/Installation-using-Vagrant) before try to test the procedures.

# Provisioning _magma-test_ and _magma-trfserver_ virtual machines
Both virtual machines are dedicated for testing the _magma-dev_ (AGW) machine.

## Provisioning _magma-test_
In the same host that you install the AGW using Vagrant, run the next commands:
``` bash
cd && sudo apt-get update
cd ~/magma/lte/gateway
vagrant up magma_test
# Wait 5 to 10 minutes for provisioning.
vagrant ssh magma_test
```

Now, in Vagrant _magma-test_ machine run the next commands:
``` bash
vagrant@magma_test:~$ cd ~/magma/lte/gateway/python && make
# Wait for make the tests in pyhton folder.
vagrant@magma_test:~$ cd ~/magma/lte/gateway/python/integ_tests && make
# Wait for make the tests in integ_tests folder.
```

## Provisioning _magma-trfserver_
In the same host that you install the AGW using Vagrant, run the next commands:
``` bash
cd && sudo apt-get update
cd ~/magma/lte/gateway
vagrant up magma_trfserver
# Wait 5 to 10 minutes for provisioning.
vagrant ssh magma_trfserver
```

Now, in Vagrant _magma-trfserver_ machine run the next commands for start the server that generate uplink/downlink traffic:
``` bash
cd && disable-tcp-checksumming
trfgen-server
```

## Running S1AP tests
In `_magma-test_` machine, go to the folder `~/magma/lte/gateway/python/integ_tests` and run wither individual tests or the full suite of tests:
* **Individual test(s):** `make integ_test TEST=<_test(s)_to_run_>`
* **All tests:** `make integ_tests`

**Note:** The traffic tests will fail as traffic server (_magma-trfserver_ virtual machine) is not running in this setup. Look at the section below on running traffic tests.

## Running uplink/downlink traffic tests
Is recommended disable the TCP checksumming in all virtual machines. Before, this task was performed on the _magma-trfserver_ machine. Then, do the same procedure in _magma-dev_ and _magma-test_ machines:
``` bash
# Disable TCP checksumming for magma-dev. In host, execute the next command
cd ~/magma/lte/gateway
vagrant ssh magma
vagrant@magma-dev:~$ disable-tcp-checksumming
vagrant@magma-dev:~$ exit
```

Next, repeat the same sequence of commands in _magma-test_ machine:
``` bash
# Disable TCP checksumming for magma-test. In host, execute the next command
cd ~/magma/lte/gateway
vagrant ssh magma_test
vagrant@magma-test:~$ disable-tcp-checksumming
vagrant@magma-test:~$ exit
```

With the TCP checksumming disable in all machines, you can execute the `integ_tests` in _magma-test_ machine. For this, run the next commands:
``` bash
# In host
cd ~/magma/lte/gateway
vagrant ssh magma_test
# Guarantee that all machines are up and the _magma-trfserver_ machine is running the trfgen-server
vagrant@magma-test:~$ cd ~/magma/lte/gateway/python/integ_tests && make