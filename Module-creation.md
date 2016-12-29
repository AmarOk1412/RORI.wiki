# Description
A module is a python3 script which is activated when a condition is fulfilled. This script can be passive (store data for examples) or active (send actions to endpoints).


# rori library
rori is a little python3 library which helps you to create modules.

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

### Connect to API

### PYTHONPATH

# Write your module

## General structure

## Passive/active

## Internationalization

## TODO
enlever le début

# Enable your module

## How your module will be called

## TODO
dépendances