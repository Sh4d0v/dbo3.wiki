## Enable the API
For security purposes the API is disabled by default and must be enabled before you can start issuing commands.

Open the API configuration (located at `Server/appsettings.Production.json`)

Set the `Api.Enabled` field to `true` as shown below:

<img width="283" height="63" alt="image" src="https://github.com/user-attachments/assets/bf3d09c5-6233-4b30-bbda-4d88d0583d8d" />

Optionally change the `Hosts` field to listen on your desired network ports.

## Grant API Access
Before you can authenticate with the API you must have created a user account within the game.

After creating an account open the server console and issue the following command:
```bash
api [name] true
```

That command will grant the specified account access to authtenticate with the API.

You are now ready to request an authentication token from our API, [click here](https://github.com/Sh4d0v/dbo3/wiki/API-Authentication) to learn how.