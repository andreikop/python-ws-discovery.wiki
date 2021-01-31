### 1. Support the following basic data communications use cases with asyncio semantics (awaitable operations):

**Sending data**

* sending WS-Discovery SOAPEnvelope [[message objects|https://python-ws-discovery.readthedocs.io/en/latest/envelope.html#wsdiscovery.envelope.SoapEnvelope]] as defined in the generic [base daemon](https://python-ws-discovery.readthedocs.io/en/latest/daemon.html#wsdiscovery.daemon.Daemon)
* sending WS-Discovery [[UDP messsage objects|https://python-ws-discovery.readthedocs.io/en/latest/udp.html#wsdiscovery.udp.UDPMessage]] with support for unicast, multicast, retrying etc.

**Receiving data**

* receiving WS-Discovery SOAPEnvelope [[message objects|https://python-ws-discovery.readthedocs.io/en/latest/envelope.html#wsdiscovery.envelope.SoapEnvelope]] as [[defined|https://python-ws-discovery.readthedocs.io/en/latest/daemon.html#wsdiscovery.daemon.Daemon.envReceived]] in the generic [base daemon](https://python-ws-discovery.readthedocs.io/en/latest/daemon.html#wsdiscovery.daemon.Daemon)

### 2. Support additional use cases for integrating WS-Discovery into asyncio-based applications ###

* TBD