# Description
An **entry point** is an application which get data and send it to `rori_server`. For example, it can be a chat which send what users are saying, or an alarm which send the current time or a meteo station which send the meteo, etc.  
[Irc Entry Module](https://github.com/AmarOk1412/irc_entry_module) is an entry point which process messages from an IRC channel.


# Sending data
An entry point can be written in all languages, the application just need to send understandable messages to RORI. Thus, the RORIData structure was created and this structure is the basis of every communication.

## RORIData
A message between 2 nodes is represented by a json object:
```json
{
  "author":"This is the author of the message",
  "content":"This is the content of the message",
  "client":"This is the name of the entry point",
  "datatype":"This is the datatype of a message (please read the endpoint wiki page)",
  "secret":"This is the password of the entry point"
}
```

## Tls
All communication must be secured. Or the server will not process the message send by the entry point.

## rori\_utils
A rust library exists in order to facilitate the programming of an entry point. You can read the dedicated wiki page or visite the [repository](https://github.com/AmarOk1412/rori_utils).


# Configuration
For security purpose, an entry point must be authorized to communicate with `rori_server`. To do so, we need to write into the configuration of the entry point and the server.

## Entry point side

You just need to create a secret (and write it in every RORIData).

## Server side

In `config_server.json` (`rori_server`), you just have to write:
```json
 "authorize": [
   {
     "name":"name of your module",
     "secret":"SHA256 of your password"
   }
 ]
```
## Note

In the future, an interface will be created to directly register an entry point.