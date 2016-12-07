Similar to the chat service, the Room Service provides real time support for chat room conversations using **Room** objects and listeners to receive events.  When the service is instantiated as part of the SymphonyClient it will automatically detect room updates that the BOT user is a member of.  As a result the service will create, cache and populate the Room object with associated room details and membership. This is then followed up with a notification event to all registered service callbacks that a new Chat room has been created.  

In addition, the service provides callbacks for various room events such as new member joins...etc

The room service is accessible through the SymphonyClient

    symClient.getRoomService();

## Listening for Room events 

## Room Object

## Adding a Room listener 

## Searching for a room

## Adding a Room
