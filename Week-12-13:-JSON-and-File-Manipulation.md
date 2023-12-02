This content is copied and/or modified from Champlain College Canvas Materials, which reference Chapter 14 of Automate the Boring Stuff in Python, or from the materials linked underneath the respective sections. This is for note-taking purposes only. 

***

# JSON Data and APIs Introduction

JSON = JavaScript Object Notation
* Format data as human readable string with data stored as attribute–value pairs and arrays
* Many websites will offer JSON content as an `application programming interface (API)`
  - APIs are accessed with an URL, and the data returned is formatted in a way that machines can interact with. JSON is commonly used because it can be read by both machines and humans 
* Documentation is needed for the URLs your program requests in order to get the data you want, as well as the general format of the JSON data structures that are returned.
  - Websites should offer documentation of this
  - Sometimes the API requires a key that needs to be requested from the web developers 

***

# Python's JSON Module

The json module can translate between string and JSON. 
* JSON can only store the following kinds of Python values: strings, integers, floats, Booleans, lists, dictionaries, and NoneType. 
* Pass JSON data into `json.loads()` to translate to string 
  * Python dictionaries are not ordered, so the key-value pairs may appear in a different order when you print the dictionary translation of JSON
* `json.dumps()` translates a python value into a string of JSON