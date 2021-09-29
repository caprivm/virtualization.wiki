**caprivm** (jcaviede@nttdata.com)

# Description
Facebook Magma is an open-source software platform that gives network operators an open, flexible and extendable mobile core network solution. For more information, see [Official Page](https://www.magmacore.org/).

The solution architecture is composed by three key modules: 

* **Access Gateway:** The Access Gateway (AGW) provides network services and policy enforcement. In an LTE network, the AGW implements an evolved packet core (EPC), and a combination of an AAA and a PGW. It works with existing, unmodified commercial radio hardware.

* **Orchestrator:** Orchestrator is a cloud service that provides a simple and consistent way to configure and monitor the wireless network securely. The Orchestrator can be hosted on a public/private cloud. The metrics acquired through the platform allows you to see the analytics and traffic flows of the wireless users through the Magma web UI.

* **Federation Gateway:** The Federation Gateway integrates the MNO core network with Magma by using standard 3GPP interfaces to existing MNO components. It acts as a proxy between the Magma AGW and the operator's network and facilitates core functions, such as authentication, data plans, policy enforcement, and charging to stay uniform between an existing MNO network and the expanded network with Magma.

![Facebook Magma Architecture](https://github.com/caprivm/EVERIS_MAGMA/blob/master/docs/images/Magma_Architecture.jpg)

## Join the Magma Community

Mostly, the Facebook Magma team use [this Slack Channel](https://join.slack.com/t/magmacore/shared_invite/zt-g76zkofr-g6~jYiS3KRzC9qhAISUC2A) for technical and functional discussions about the Access Gateway (the main component in the architecture).