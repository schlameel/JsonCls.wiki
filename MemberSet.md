# MemberSet
MemberSets act like filters on output of the JSON.  By default the `JsonCls.json()` will output all attributes.  MemberSet allows you to define a set of Members that will be output on a call to `json(member_set=<member_set>)`.
    
    class Box(JsonCls):
        height = Member()
        width = Member()
        depth = Member()
        color = Member()
        texture = Member()
        dimensions = MemberSet(height, width, depth)
        visual_elements = MemberSet(color, texture)

        def __init__(self, height, width, depth, color, texture):
            super(Box, self).__init__()
            self.height = height 
            self.width = width
            self.depth = depth
            self.color = color
            self.texture = texture

    box = Box(height=20, width=10, depth=30, color="white", texture="carbon.png")
    
    print box.json(member_set=box.dimensions)
    Prints:
    { "height" : 20, "width" : 10, "depth" : 30}
    
    print box.json(member_set=box.visual_elements, indent=2)
    Prints:
    { 
      "color" : "white", 
      "texture" : "carbon.png" 
    }
    
