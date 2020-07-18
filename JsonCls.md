JsonCls
=======

JsonCls is a Python package for mapping between JSON and Python objects.  In order to define the mapping, you create a subclass of the `JsonCls` class and define `Member` attributes that describe the JSON.

JsonCls relies on the standard Python json package to do the conversion of a 
JSON string to Python dict.  JsonCls then maps the dict to your Python classes.

## Base Class - JsonCls
When creating classes, inherit the JsonCls class.

	from jsoncls import JsonCls, Member
	
	class MyClass(JsonCls):
		pass
	
### .json()
The `json()` method provides both input and output.
#### Input
When `json()` receives an unnamed parameter or a parameter named 'json_in', the provided JSON will be mapped into the object.  The supplied JSON can be a JSON string or a Python `dict` (which would be the output of `json.loads()`.  It is unnecessary to call `json.loads()` prior to calling `JsonCls.json()`).  JsonCls uses standard Python json package to decode a provided string and does not catch any Exceptions, so any errors in the provided JSON will be passed back to your application.  The returned value of `json(json_in)` is `self`, so you can do things like:
	
    class Character(JsonCls):
        name = Member()
        actor = Member()
        film = Member()
	
    json_str = '{ "name" : "Dead Collector", \
                  "actor" : "Eric Idle",\
                  "film" : "Monty Python and the Holy Grail" }'
    character = Character().json(json_str)
	
#### Output
If `json()` is called without providing any JSON, it will return JSON, by default as an unformatted string.
* as_dict (bool) - get the JSON back as a dict rather than as a string
* indent (int) - format the JSON string and indent it by the specified amount
* member_set - see [MemberSet](MemberSet)

### Examples
    
    from jsoncls import JsonCls, Member
    class Box(JsonCls):
        height = Member()
        width = Member()
        depth = Member()
    
    box = Box()
    box.height = 4
    box.width = 3
    box.depth = 5
    print box.json()
    Prints:
    {"width": 3, "depth": 5, "height": 4}
    
    print box.json(indent=2)
    Prints:
    {
      "width": 3, 
      "depth": 5, 
      "height": 4
    }
    
    box.json(as_dict=True)
    Yields a dict:
    {'width': 3, 'depth': 5, 'height': 4}
    
### Notes
+ Unmapped JSON elements are ignored on ingest.
+ JsonCls uses a Python metaclass to create the Python classes.
