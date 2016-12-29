# Description
A module is a python3 script which is activated when a condition is fulfilled. This script can be passive (store data for examples) or active (send actions to endpoints).


# rori library
_rori_ is a little python3 library which helps you to create modules.

## Description
In this library you can found some useful objects:

### RORI
This objects give you some utils to manipulate the API from the `rori_server` and some functions:
```python
set_language(self, new_lang)
```
Change the language for RORI, see the Internationalization section.

```python
getClientFor(self, user, datatype)
```
Get current endpoints compatible with the given datatype for a given user.

```python
send(self, destination, data)
```
Send data (a RORIData string) to endpoint at id destination.

```python
send_for_best_client(self, datatype, user, content)
```
Send content (a RORIData string) to the best endpoint compatible with datatype for the given user.

```python
send_to_all_client(self, datatype, user, content, client)
```
Send content (a RORIData string) to all endpoints compatible with datatype for the given user.

```python
get_localized_sentence(self, id, data)
```
Get a sentence for current language.

### RORIData

To create a RORIData object (see **entry point** wiki page)

### RORIEmotions

This class manipulates attributes which describes RORI. All attributes are between -100 and 100. For example, an attribute can be the attribute "happy".


```python
get_attr(self, attribute)
```
Get the value of an attribute (return an integer)

```python
is_present(self, attribute)
```
Test if an attribute is present in the database.

```python
set_attr(self, attribute, newValue)
```
Change the value of an attribute (newValue is a string)

### RORIModule
The basis of a module class. It will be explained later.

## Configuration
You need to configurate the library before using it.

### Connect to API
The first thing to do is to create a `config.json` file:
```json
{
  "lang":"en",
  "secret":"secret",
  "base_url":"127.0.0.1",
  "port":"3000"
}
```
In this file you can find the default language, the secret and the base_url:port of your `rori_server`.

### PYTHONPATH
You may need to call the library from everywhere. The library don't have an install script yet, so you can modify your PYTHONPATH environment variable to call the lib (`from rori import RORIModule, RORIData` for example).

# Write your module

## General structure
The general structure is pretty simple:
```python
m = Module(sentences)
m.process(RORIData(author=author, content=content, client=client, datatype=datatype, secret=""))
print(m.continue_processing())
```
So, to write a script, you just have to write the _process_ function in a _Module_ class like:
```python
from rori import RORIModule, RORIData
import sys
import random

class Module(RORIModule):
    def process(self, data):
        # If RORI is not enough happy, can say no
        happy = self.rori.emotions.get_attr('happy')
        if happy < -10 and random.randint(0,3) is 1:
            string_to_say = self.rori.get_localized_sentence('later', self.sentences)
            res = self.rori.send_for_best_client("text", data.author, string_to_say)
            return
        res = self.rori.send_for_best_client("music", data.author, "start")
        # Change emotion
        self.rori.emotions.set_attr('happy', str(happy + 30))
        # Return result to client
        if res is not None:
            string_to_say = self.rori.get_localized_sentence('playMusic', self.sentences)
            res = self.rori.send_for_best_client("text", data.author, string_to_say)
        else:
            string_to_say = self.rori.get_localized_sentence('cant', self.sentences)
            res = self.rori.send_for_best_client("text", data.author, string_to_say)
        # We don't want more actions
        self.stop_processing = True
```

## Passive/active
At the end of the example, you can see `self.stop_processing = True`. In fact, a script can be active (send actions to endpoint) or passive (don't send actions). But when a script make some actions, in general, other modules can be ignored. So, if we want to stop calling modules, we can set stop_processing to True and RORI will not activate modules with a lower priority.

## Internationalization
In the previous example, the line `self.rori.get_localized_sentence('later', self.sentences)` contains `self.sentences`. This is for example a `self.sentences` object:
```python
sentences = """{
      "playMusic": {
        "en":"Music!",
        "fr_FR":"Musique !"
      },
      "cant": {
        "en":"I can't detect endpoint for music command",
        "fr_FR":"Je ne trouve pas de sortie pour la musique..."
      },
      "later": {
        "en":"No, I don't want some music for now.",
        "fr_FR":"nope, j'ai pas envie de musique pour le moment."
      }
     }
    """
```
Here, we can describe some sentences in different languages.

## TODO
For now, the code calling a module is a little bit dirty. We must write in the script file these lines:
```python
# TODO, in the future, RORI will have to do this in Rust
if len(sys.argv) == 5:
    author = sys.argv[1][1:-1]
    content = sys.argv[2][1:-1]
    client = sys.argv[3][1:-1]
    datatype = sys.argv[4][1:-1]
    sentences = """{
      "playMusic": {
        "en":"Music!",
        "fr_FR":"Musique !"
      },
      "cant": {
        "en":"I can't detect endpoint for music command",
        "fr_FR":"Je ne trouve pas de sortie pour la musique..."
      },
      "later": {
        "en":"No, I don't want some music for now.",
        "fr_FR":"nope, j'ai pas envie de musique pour le moment."
      }
     }
    """
    m = Module(sentences)
    m.process(RORIData(author=author, content=content, client=client, datatype=datatype, secret=""))
    print(m.continue_processing())
else:
    print("usage: python3 module.py author content client datatype")
```
It must be automatic.

# Enable your module
Now, your module is written, you need to enable it in `rori_server`. When `rori_server` receives data from an entry point, a **datatype** is given. This **datatype** describes a set of modules which process this type of data. So, the server will call modules enabled in file `DATATYPE.json` (`text.json` if datatype = text). To enable your module you need to write in `DATATYPE.json`:
```json
{
  "name":"your module name",
  "desc":"your module description",
  "img":"the path of an image to describe the module",
  "enabled":true/false,
  "condition":"the condition to activate the module",
  "path":"the path of your script in rori_modules/",
  "priority":the priority of your module,
  "deps":the dependencies of your module
}
```
For example:
```json
{
  "name":"music_launcher",
  "desc":"Launch a random music from player",
  "img":"rori_modules/music/music_launcher/_min.jpg",
  "enabled":true,
  "condition":"^(musi(c|que) ?!?)|((play|lance|joue).{1,30}(musi(c|que) ?!?))$",
  "path":"music/music_launcher/module.py",
  "priority":0,
  "deps":[]
}
```
This is an example of a text module (the condition is a regex, so the module will be called if the regex match the content received).

## How your module will be called
All modules with the same priority are called in parallel (will be... for now it's sequential). priority = 0 is the higher priority. Then when all modules are finished, the priority changes and it starts again.

## TODO
For now, dependencies between modules are not implemented. Moreover, the [website](https://github.com/AmarOk1412/RORI_www) will have a page to install new modules.