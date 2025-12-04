Welcome to the picobus wiki!

# General Architecture

* UNIX socket (maintained by Broker) as central access point for all clients/services.
* Broker listens on inbound connections on UNIX socket and handles messages received on those connections
* Clients send subscription messages to subscribe for one or more specific topics
* Clients send publish messages to send data to a specific topic
* Broker maintains subscriptions and forwards publish messages to services that have subscribed for that topic

# Message Types

* Connect (CONN): is sent by client to Broker to establish a logic connection. This must be the first message sent to Broker.
* Subscribe (SUB): is sent by a client to Broker to establish a new subscription for a specific topic. Broker sends published data to subscribing clients.
* Publish (PUB): is sent by a client to Broker for a given topic, which then is forwarded to any subscribers of that topic.
* Unsubscribe (UNSUB): is sent by a client to Broker to unsubscribe from the given topic. Broker then does not send any messages for the respective topic to the unsubscribing client.
* Auth request (AUTHREQ): sent by Broker to a client to ask for authentication credentials (if required), or inform client that no authentication is required.
* Authentication reply (AUTH): sent by client to Broker as reply to a Auth request, containing the client's authentication.
* Data (DATA): sent by Broker to subscribed clients to forward an application-layer message
* Acknowledgement (ACK): sent by Broker to publishing client as reply to a PUB message. Either is a positive confirmation that a PUB message was received and processed, or a negative conformation in case of an error (e.g. because Broker had to drop message).

# Envelope

The following structure holds true for all messages exchanged between Broker and clients:

* Field 0 (uint8): protocol version
* Field 1 (int8): message type identifier (PUB, SUB, UNSUB, AUTHREQ, AUTH, DATA, ACK, CONN)
* Field 2 (uint32): payload size (in bytes)
* Payload Data (binary) whose format depends on the message type

# Authentication

Clients may need to authenticate against Broker before being allowed to send any message to the broker. Broker sends AUTHREQ message to connecting client (after successful processing of initial CONN message). If authentication IS required, client then is expected to answer with an AUTH message containing the credentials according the AUTHREQ message. If client does not answer with correct AUTH message, Broker automatically terminates the connection to the client. The same is true if client fails to answer within a certain timeout.

# Security

Encryption/decryption of data exchanged between Broker and clients is outside scope of this specification for now and likely to be implemented in future versions of picobus, e.g. by running mTLS over the Unix Domain Socket.

# Client Identification

Each client is uniquely identified by a Client Identifier (string). Two clients are not allowed to use the same Client Identifier. If two clients use the same identifier, second client's connection attempt is rejected. Client Identifiers are used in DATA messages to denote the original sending client.