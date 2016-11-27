# IN-PROGRESS / DRAFT
Welcome the the Symphony Java Client (SJC) wiki!

If you're the type of person to just jump in feet first then take a look at the example code [here](https://github.com/symphonyoss/symphony-java-client/tree/master/symphony-client-examples/src/main/java/org/symphonyoss/examples) and start with the **chatsession** example.

The Symphony java client provides a real-time wrapper around the Symphony REST API's to simplify the creation of chat sessions, room access, presence, messaging and more... The client provides a set of logical services representing supported features of the Symphony platform. Services support real-time events through feature based listeners and communication objects. Access is not limited to the services as all underlying Symphony client implementations are exposed for advanced use or creation of your own service.

The goal is to get developers to focus on functional development vs the scaffolding required to establish and communicate over the network.

This documentation will attempt to break down each part of the SDK in order to help users understand and use the services provided. 


## SJC Basic Design Overview

The SJC design is based on three layers.

* Symphony LLC REST API generated endpoints and models.  These should be treated as primitives in terms of Symphony network communications and supported actions.
* SJC Clients which abstract the generated endpoints and models (including versions) to provide a concise set of SDK features that are assembled by calling one or more generated endpoints. In simple terms, clients provide functional methods that are linked to common unified communications actions.  Examples streamsClient.sendMessage(aMessage) or presenceClient.getUserPresence(id)
* SJC Services provide higher level abstractions to support real-time capabilities within a BOT application.  In essence, services provide all the scaffolding to manage Chat, Room, Presence, and general message features.  This allows the developer to focus on use cases vs worrying about all the underlying mechanics. All services leverage SJC clients to communicate with Symphony POD and Agent network components.  It's highly recommended that services be uses vs lower level client implementations.  

Nothing prevents a developer from using any layer directly, but it's highly recommended to use services vs lower level client implementations.

The following diagram provides a high level design overview:
![SJC Design](https://github.com/symphonyoss/symphony-java-client/blob/gh-pages/doc/images/sjc-design.png)

