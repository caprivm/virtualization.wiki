Actually, Facebook Magma provides some tests for the S1AP interface running a procedure based on 3 virtual machines. The tests are based on S1AP procedures and uplink/downlink traffic through AGW.

**Note:** These tests assumes that you follow the [AGW installation using Vagrant](https://github.com/caprivm/EVERIS_MAGMA/wiki/Installation-using-Vagrant) before try to test the procedures.

# Provisioning _magma_test_ and _magma_trfserver_ testing virtual machines

In the same host that you install the AGW using Vagrant, run the netx commands:
``` bash
cd && sudo apt-get update
cd ~/magma/lte/gateway
vagrant up magma_test
# Wait 5 to 10 minutes for provisioning.
vagrant ssh magma_test
```

Now, in Vagrant magma_test run the next commands:
``` bash
vagrant@magma_test$ cd ~/magma/lte/gateway/python && make
# Wait for make the tests in pyhton folder.
vagrant@magma_test$ cd ~/magma/lte/gateway/python/integ_tests && make
# Wait for make the tests in integ_tests folder.

