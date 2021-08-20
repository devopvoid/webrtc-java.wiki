### Getting started with peer connections
Peer connections play the central part of WebRTC. The following will show you how to initiate peer connections with webrtc-java.

#### Signaling
This project does not provide any signaling protocol! Signaling can be implemented in many different ways, thus it is up to you to implement your own signaling component or use any existing one.

#### Initiating peer connections
Let's get started with the most basic peer connection.

First of all, you need to create a `PeerConnectionFactory`. With it you can create peer connections. Each peer connection requires a `RTCConfiguration` which defines how the connection is set up. The second to the configuration you need to provide an implementation of the `PeerConnectionObserver` interface. This interface has a bunch of `default` callback methods - only one is mandatory.

```java
PeerConnectionFactory factory = new PeerConnectionFactory();

// Define a STUN-server to provide ICE candidates to the remote peer.
RTCIceServer iceServer = new RTCIceServer();
iceServer.urls.add("stun:stun.l.google.com:19302");

RTCConfiguration config = new RTCConfiguration();
config.iceServers.add(iceServer);

// Provide an simple PeerConnectionObserver with the only mandatory callback method.
RTCPeerConnection peerConnection = factory.createPeerConnection(config, candidate -> { /* transmit the candidate over a signaling channel */ });

// When you are done with the WebRTC session.
peerConnection.close();
factory.dispose();
```
