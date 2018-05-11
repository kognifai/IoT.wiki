The hardware usage on the edge will vary depending on whether a full stack of products including edge gateway, storage, stream analytics, and presentation is deployed, or if just an Edge gateway is deployed. For situations where the Kognifai Edge gateway is deployed in a standalone configuration, the hardware requirements are small, but they will of course depend on how many sensor values that will be handled per second.

Clients can either deploy the software on existing hardware, or Kongsberg may provide the hardware and the software as a part of a turn-key solution. In both cases it is strongly recommended that the hardware has a TPM 2.0 chip in order to protect secrets and configuration stored at the edge.

# IoT Device Connectors

Kognifai Edge Gateway supports two types of connectors **Integrated Connectors** and **Custom/System specific connectors**. In this section, you will learn about these two types of connectors and how they are different with each other.

The following figure illustrates the Koginifai Connectors:
![Integrated Connectors](https://github.com/kognifai/IoT_Documentation/blob/master/Kognifai%20Connectors%20.png?raw=true)

 Integrated connectors are part of the Kognifai Edge software build. They work as clients to consume data from third party systems for example OPC DA or OPC U/A servers. Integrated connectors can be managed and re-configured from a remote location.

#### Custom/System specific connectors 

Connectors can be built using the Kognifai Edge connector SDK. These connectors will then be used to query client systems at the edge location and push data to the Kognfai Edge gateway over the MQTT protocol. The Kognifai Edge gateway will then receive, buffer and forward messages received.

![](https://github.com/kognifai/IoT_Documentation/blob/master/PlatformRefArch.png?raw=true)

## What do I need to create a connector ?

To create a connector, you need a client library which understands the **_MQTT standard_** :

- MQTT is a popular and wellknown publish subscribe protocol
- The Kognfai Edge gateway hosts a MQTT server endpoint
- In order to send messages to the Kognifai edge gateway, you just publish messages to a MQTT topic

You need to send messages which are serialized in such a way that the Kognifai Edge Gateway understands them:

- The Kognifai Edge Gateway uses Google protobuf for serialization
- The protobuf schema is part of the Connector SDK
- Since both MQTT and Protobuf are supported in a wide range of programming languages, it will be possible to create connectors using almost any programming language
