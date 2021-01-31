### 1. Support basic data communications use cases with asyncio semantics, ie. awaitable operations

* sending WS-Discovery SOAPEnvelope [[message objects|https://python-ws-discovery.readthedocs.io/en/latest/envelope.html#wsdiscovery.envelope.SoapEnvelope]] as defined in the generic [base daemon](https://python-ws-discovery.readthedocs.io/en/latest/daemon.html#wsdiscovery.daemon.Daemon)
* sending WS-Discovery [[UDP messsage objects|https://python-ws-discovery.readthedocs.io/en/latest/udp.html#wsdiscovery.udp.UDPMessage]] with support for unicast, multicast, retrying etc.
* receiving WS-Discovery SOAPEnvelope [[message objects|https://python-ws-discovery.readthedocs.io/en/latest/envelope.html#wsdiscovery.envelope.SoapEnvelope]] as [[defined|https://python-ws-discovery.readthedocs.io/en/latest/daemon.html#wsdiscovery.daemon.Daemon.envReceived]] in the generic [base daemon](https://python-ws-discovery.readthedocs.io/en/latest/daemon.html#wsdiscovery.daemon.Daemon)

### 2. Support integrating WS-Discovery into asyncio-based applications

Some ideas:

* allow for registering async callbacks for when a (particular type of) message is received
* expose awaitables for when a (particular type of) message is received
* expose higher-level awaitables with discovery outcome semantics e.g. "service found", possibly returning all related objects ie. service, message, etc.