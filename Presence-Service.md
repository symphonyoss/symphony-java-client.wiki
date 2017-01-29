**Until further notice, all real-time presence updates are now disabled.  Presence poll methods could create significant stress on the Symphony POD instance.**

The presence service is intended to keep track of all presence updates on a given Symphony instance (POD).  This is handled through polling for the presence of all users on the network.  Like other services, listeners can be registered supporting notification of presence changes. 

    //Retrieve presence service from symphony client.
    symClient.getPresenceService()


## Registering a listener

    class aClass implements PresenceListener{
    ...
    symClient.getPresenceService().addListener(this);


    //Presence update from listener
    void onUserPresence(Presence presence){

    }
