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

Weather JSON Exercise: 
* [Week 12 JSON Weather Data Not Complete Exercise](https://docs.google.com/document/d/1pAUgXXQajrnxGm2kzglbAKqN13pGgNC9z1k8SyRtMUE/edit?usp=sharing )
* [Complete Code](https://github.com/savannahc502/SavC-TechJournal-CSI160/blob/main/JSON%20Weather.py)
  - To run the program, use the CLI and type something like `"JSON Weather.py" San Francisco, CA` from the right directory 
  - Won't work without the key for the API URL, but it's a good example. 

*** 
# JSON Videos Notes: Request Module
* `import requests`
* `requests.get()`
* `insertvariable.json()`

Use Case: 
```
import requests

url = 'https://randomuser.me/api'

# Get the response from the web server
response = requests.get(url)
# Extract the json data from the response
random_user = response.json()
```

Manual way to get the first name from the API above: 
```
first_name = random_user['results'][0]['name']['first']
```
* You can use a json viewer website to better visualize the path of nested lists and dictionary indexes you will need to request from. 
  - Remember list indexes start at 0!
* You can also can use the python console in PyCharm to better visualize the indexing. 
  - 

Change the url in the above to `url = 'https://randomuser.me/api?results=50'`to get 50 users. Then you can iterate throughout like so: 
```
for user in random_users['results']:
  print(user['name']['first'], user['name']['last'])
```

You could also do: 
```
for i, user in enumerate(random_users['results']):
  print(i, user['name']['first'], user['name']['last'])
```

LetsGoWally2023!
***
Extra Videos to Watch: 
* Advanced tricks and elegant techniques: https://youtu.be/VBokjWj_cEA
* More about Web Page Requests: https://youtu.be/tb8gHvYlCFs
* List Slicing and List Comprehensions: https://youtu.be/HobjHIpLhZk