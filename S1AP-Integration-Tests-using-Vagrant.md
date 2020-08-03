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
vagrant@magma_test$ cd ~/magma/lte/gateway/python && make
# Wait for make the tests in pyhton folder.
vagrant@magma_test$ cd ~/magma/lte/gateway/python/integ_tests && make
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
From `_magma-test_' machine, go to the folder `~/magma/lte/gateway/python/integ_tests` and run wither individual tests or the full suite of tests:
* **Individual test(s):** `make integ_test TEST=<_test(s)_to_run_>
* **All tests:** make integ_tests

**Note:** The traffic tests will fail as traffic server (_magma-trfserver_) is not running in this setup. Look at the section below on running traffic tests.

## 