# Description
An endpoint is a node which receives orders from `rori_server` and execute these commands. For example, it can be a bot in a chat which writes what `rori_server` sends, or executes shell commands, etc.

# Configuration
To create an endpoint, you need to connect it to `rori_server` and you need to register the `rori_server` to avoid someone to send commands to your endpoint.

## Create openssl key
First, all connections must be secured. You need to create a private key and a certificate for your endpoint. For more details, please read the documentation of `openssl`, but you can use this command:
`openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem`

## Authorize rori_server
The `rori_server` connected to your endpoint will send RORIData with a given name and a given secret. You need to store this name and this secret somewhere to be sure this is the good server.

## Register your endpoint
In `config_server.json` (`rori_server`), you need to authorize your endpoint. You just need to write: 
```json
"authorize": [
  {
    "name":"your endpoint name",
    "secret":"sha256 of your endpoint's password"
  },
]
```
By the way, when you start your endpoint, you need to send a `register` RORIData:
```json
{
  "author":"your username",
  "content":"ip:port|compatibletype1|compatibletype2|...",
  "name":"endpoint name",
  "datatype":"register",
  "secret":"your endpoint's password"
}
```

# Examples

## rori_utils

A rust library exists in order to facilitate the programming of an endpoint. You can read the [README.md](https://github.com/AmarOk1412/rori_utils) in the dedicated repository.

## Complete examples
[Desktop Endpoint](https://github.com/AmarOk1412/rori_desktop_endpoint) is an endpoint which executes shell commands and start/stop music (understand _shell_ and _music_ datatypes)
[Irc Entry](https://github.com/AmarOk1412/irc_entry_module) is an endpoint which writes on an IRC channel what `rori_server` send (understand _text_ datatype).

## Configuration files
For example, this is the configuration file of [Desktop Endpoint](https://github.com/AmarOk1412/rori_desktop_endpoint):
```json
{
 "ip":"127.0.0.1",
 "port":"1414",
 "rori_ip":"127.0.0.1",
 "rori_port":"1412",
 "owner":"AmarOk",
 "name":"rori_desktop_client",
 "compatible_types":"music|shell",
 "cert":"key/cert.pem",
 "key":"key/key.pem",
 "secret":"secret",
 "authorize": [
   {
     "name":"rori_server",
     "secret":"2BB80D537B1DA3E38BD30361AA855686BDE0EACD7162FEF6A25FE97BF527A25B"
   }
 ]
}
```