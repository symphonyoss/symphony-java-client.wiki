## Creating a session

All calls into Symphony host systems require authorization and session keys. 

In order to obtain keys, the application requires the following:

* **BOT Client Certificate** (p12), where the CN= is equal to the bot user name.  The certificate password is also required.
* **Server Truststore file**, contains the certificate authority certs for all servers the application will connect to.  The truststore password is also required.
* **Keymanager URL**, this could be both Symphony provided on the host POD or local HSM backed.
* **Session Authorization URL**, where session tokens are generated

The SDK makes it easy to generate an authorization model through use of the **AuthorizationClient**. 
> 
            

            //Model holding generated session keys. 
            SymAuth symAuth;

            //Init the Symphony authorization client, which requires both the key and session URL's.  In most cases,
            //the same fqdn but different URLs.
            AuthorizationClient authClient = new AuthorizationClient(
                    System.getProperty("sessionauth.url"),
                    System.getProperty("keyauth.url"));


            //Set the local keystores that hold the server CA and client certificates
            authClient.setKeystores(
                    System.getProperty("truststore.file"),
                    System.getProperty("truststore.password"),
                    System.getProperty("certs.dir") + System.getProperty("bot.user") + ".p12",
                    System.getProperty("keystore.password"));

            //Create a SymAuth which holds both key and session tokens.  This will call the external service.
             symAuth = authClient.authenticate();


### Using a custom HTTP Client
