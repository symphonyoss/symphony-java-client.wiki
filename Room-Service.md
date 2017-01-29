Similar to the chat service, the Room Service provides real time support for chat room conversations using **Room** objects and listeners to receive events.  When the service is instantiated as part of the SymphonyClient it will automatically detect room updates that the BOT user is a member of.  As a result the service will create, cache and populate the Room object with associated room details and membership. This is then followed up with a notification event to all registered service callbacks that a new Chat room has been created.  

In addition, the service provides callbacks for various room events such as new member joins...etc

The room service is accessible through the SymphonyClient


    //From SymphonyClient symClient...
    //...
    symClient.getRoomService();

## Listening for Room events 
The **RoomServiceListener** can be registered to the service in support all room event callbacks. 

     class aClass implements RoomServiceListener{
     ...
     SymphonyClient symClient...

     symClient.getRoomService().addRoomServiceListener(this);
     ...


## Room Object
The **Room** object provides a structure defining properties, membership and registered listeners (**RoomListener**) to detect new message events.  Room objects can be constructed manually or automatically generated through service detection.  Again, room objects require registration of RoomListener interfaces for the room service to generate callback messages (**SymMessage**).  

### Manually create room, Register, Send message, listen for messages
     class aClass implements RoomListener{
     ...
            
     Room room = new Room();
     //Room stream can be found through search 
     room.setStream(roomStream);  
     room.setId(stream.getId());
     
     //Add a listener to the room for new incoming message events
     room.addListener(this);

     //You have to join the room in order for the service to issue new message events
     //Note this is "join" vs "add" or "create".  Logically you are joining the room conversation. 
     symClient.getRoomService().joinRoom(room);

     //Send a message to the room.
     symClient.getMessageService().sendMessage(room, aMessage);

     //Implementation of interface method to listen for new messages
     void onChatMessage(SymMessage message){

     }
     ...


void onNewRoom(Room room);

    void onRoomDeactivatedMessage(RoomDeactivatedMessage roomDeactivatedMessage);

    void onRoomMemberDemotedFromOwnerMessage(RoomMemberDemotedFromOwnerMessage roomMemberDemotedFromOwnerMessage);

    void onRoomMemberPromotedToOwnerMessage(RoomMemberPromotedToOwnerMessage roomMemberPromotedToOwnerMessage);

    void onRoomReactivatedMessage(RoomReactivatedMessage roomReactivatedMessage);

    void onRoomUpdatedMessage(RoomUpdatedMessage roomUpdatedMessage);

    void onUserJoinedRoomMessage(UserJoinedRoomMessage userJoinedRoomMessage);

    void onUserLeftRoomMessage(UserLeftRoomMessage userLeftRoomMessage);

    void onRoomCreatedMessage(RoomCreatedMessage roomCreatedMessage);

    void onMessage(SymMessage symMessage);




## Adding a Room listener 

## Searching for a room

## Adding a Room