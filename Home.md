
This page is intended to help define a standard client library that provides a set of consistent functional services and interfaces that extends the underlying REST API.
 
Clients - Client implementations of the Symphony REST API endpoints.
Factories to support creation of v1, v2 etc 
Class
Description
Methods
Version Support
AuthorizationClient	
Supports the creation of key and session tokens.
Requires: server.trustore, client ceritificate, passwords and URL's for key/session service.
Returns an object containing both tokens.
SymAuth authenticate()
void setKeystores(serverTrustore, truststorePass, clientKeystore, keystorePass)
 
v1
DataFeedClient	Client that monitors all traffic for given endpoint when initiated.	
DataFeed createDatafeed()
MessageList getMessagesFromDatafeed(dataFeed)
v1
MessagesClient	Send messages to a stream.	
Message sendMessage(stream, message)
MessageList getMessagesFromStream(stream, since, offset, maxMessages)
v1
PresenceClient
Ability to pull presence for all or single endpoint.	
PresenceList getAllUserPresence()
Presence getUserPresence(userId)
v1
StreamsClient	Obtain stream for given context.	
Stream getStream(User)
Stream getStream(Users)
Stream getStream(UserIds)
Stream getStreamFromEmail(email)
v1
UsersClient	Lookup user detail.	
User getUserFromEmail(email)
UsergetUserFromId(userId)
v1
 	 	 	 
 
Services - Functional services that leverage the Clients to provide common capabilities and constructs that are common in unified communication platforms.
 
Class
Description
Methods
Class
Description
Methods
ChatService	
Service creates and monitors all new "Chat" sessions initiated by network endpoints.
All message traffic is monitored and compared to active chat sessions already created.
Async call-backs are implemented through listeners which can be at a service or individual chat session level.
The service requires provisioning administration rights for email lookups.
boolean addChat(Chat)
Chat getChatByStream(stream)
Chats getChats(User)
Chats getChatsByEmail(email)
boolean removeChat(Chat)
boolean registerListener(ChatServiceListener)
boolean removeListener(ChatServiceListener)
LISTENERS/Callback
ChatServiceListener
onNewChat(Chat)
onRemovedChat(Chat)
 
 
PresenceService	Service caches and maintains all POD presence. Listeners can be set to monitor presence changes.	
PresenceList getAllUserPresence()
Presence getUserPresence(UserId)
Presence getUserPresence(Email)
registerPresenceListener(PresenceListener)
removePresenceListener(PresenceListener)
 
LISTENERS/Callback
PresenceListener
onUserPresence(UserPresence)
 
MessageService	Service that accepts inbound messages from endpoints on the network and provides simplified helper methods to send messages by Chat context.	
MessageList getMessageFromUserId(userId,since, offset,maxMessages)
sendMessage(Chat, Message)
sendMessage(email, Message)
boolean registerMesssageListener(MessageListener)
boolean removeMessageListener(MessageListener)
 
LISTENERS/CALLBACK
MessageListener
onMessage(Message)
RoomService	Service manages all room subscriptions and messaging.	(TBD)
 
 
Model
