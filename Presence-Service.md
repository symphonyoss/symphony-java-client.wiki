**Until further notice, all real-time presence updates are now disabled.  Presence poll methods could create significant stress on the Symphony POD instance.**

The presence service is intended to keep track of all presence updates on a given Symphony instance (POD).  This is handled through polling for the presence of all users on the network.  Like other services, listeners can be registered supporting notification of presence changes. 

    //Retrieve presence service from symphony client.
    symClient.getPresenceService()


## Presence Listener

    class aClass implements PresenceListener{
    ...
    symClient.getPresenceService().addListener(this);


    //Presence update from listener
    void onUserPresence(UserPresence userPresence){

    }


## Presence States
The following are presence states 
    
    AVAILABLE("AVAILABLE"),
    
    BUSY("BUSY"),
    
    DO_NOT_DISTURB("DO_NOT_DISTURB"),
    
    ON_THE_PHONE("ON_THE_PHONE"),
    
    BE_RIGHT_BACK("BE_RIGHT_BACK"),
    
    AWAY("AWAY"),
    
    OFFLINE("OFFLINE");


Next Topic: [Connections Service](https://github.com/symphonyoss/symphony-java-client/wiki/Connections-Service)