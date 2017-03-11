#Mapper
By default, [JsonCls](JsonCls) will map a [Member](Member) name to the JSON element.  A Mapper provides programmatic mapping of elements to attributes.  There are included Mappers like CamelMapper which maps camelCase to Python standard attribute names (e.g. - lastName <-> last_name). 
To specify the Mapper, add a class attribute `_mapper`.
	
	json_str = '{ "firstName" : "John", "lastName" : "Cleese", "birthYear" : 1939 }'
	
	class CastMember(JsonCls):
		_mapper = CamelMapper
		first_name = Member()
		last_name = Member()
		birth_year = Member()
	
### Included Mappers
There are four included Mappers. 
+ DirectMapper - The default, this simply looks for JSON elements with the same names as the Member.
        
        json_str = '{ "color"     : "blue", 
                      "evaluator" : "Tuco Salamanca", 
                      "quality"   : "Tight, Tight, Tight" }'
        class Product(JsonCls):
            # No need to identify _mapper.  DirectMapper is the default
            color = Member()
            evaluator = Member()
            quality = Member()
        
+ CamelMapper - CamelCase to Pythonic naming
        
        json_str = '{ "size" : "Wafer Thin", "itemCount" : 1, "confirmedCount" : "just one" }'
        
        class Mint(JsonCls):
            _mapper = CamelMapper
            size = Member()
            item_count = Member()
            confirmed_count = Member()
            
+ InitialCapsMapper - Similar to CamelCase but with initial capital letters
+ NamedMapper - Provide a dict that maps the names
        
        json_str = '{ "episode" : "Whither Canada?", "num" : 1, "Original" : "1969-10-05" }'
        names = [ { 'member' : 'title', 'json' : 'episode' },
                  { 'member' : 'number', 'json' : 'num' },
                  { 'member' : 'air_date', 'json' : 'Original' } ]
        
        class Episode(JsonCls):
            _mapper = NamedMapper(names=names)
            title = Member()
            number = Member()
            air_date = Member()
            
### Roll your own
In order to create a Mapper of your own, create a class that inherits Mapper and has two methods: `toJson()` and `toMember()`. The methods should have a single, required string parameter and return a string which is the mapped name.
    
    json_str = '{ "tsrif" : 1, "dnoces" : "two", "driht" : 0b11 }'

    class ReverseMapper(Mapper):
        def toMember(self, s):
            return s[::-1] # Reverses the string

        def toJson(self, s):
            return s[::-1] # Reverses the string
    
    class Data(JsonCls):
        first = Member()
        second = Member()
        third = Member()
    
To specify exceptions to the Mapper, use the `json_name` or `path` parameters of [Member](Member).