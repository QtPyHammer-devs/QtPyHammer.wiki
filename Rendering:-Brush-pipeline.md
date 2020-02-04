At present (v0.1) QtPyHammer loads .vmf files and turns brushes into geometry which is drawn with OpenGL  
The following is the process used to convert brushes into pixels  
  

First, the `.vmf` file is loaded as a `namespace` class by `utilities/vmf.py`  
This `namespace` makes it easier to navigate the nested structure of a `.vmf` file  
In `utilities/render.py` this `namespace` is passed as an argument for loading the `.vmf` as renderable geometry into a viewport  
```python
brushes = []  
for brush in vmf.world.solids  
    brushes.append(solid.solid(brush))
```  
In utilities/solid.py the 'solid' class takes the namespace form of a .vmf brush and creates renderable geometry in a method similar to the following:
```python
class solid:  
    def __init__(self, namespace):  
        # triangle_of = side.plane: "(X Y Z) (X Y Z) (X Y Z)" --> A.xyz, B.xyz, C.xyz
        raw_planes = [triangle_of(s) for s in namespace.sides]  
        raw_vertices = list(itertools.chain(*raw_planes))  
        self.faces = [] # cheap & dirty method  
        # self.planes = the unit-vector & distance representing each namespace.side.plane
        for tri, plane in zip(string_planes, self.planes):  
            this_face = [*tri]  
            normal, distance = plane  
            for v in raw_vertices:  
                if v not in tri:  
                    v_dist = vector.dot(v, normal)  
                    if distance - .5 < v_dist < distance + .5: # is on plane within .5hu  
                        this_face.append(v)  
            this_face = vector.sort_clockwise(this_face, normal)  
            self.faces.append(this_face)  
```  
This method is inaccurate as it relies on the incorrect assumption that every vertex that makes up a brush is stored in the namespace (plenty of brushes don't do this)  
The planned replacement generates large quads on each plane and slices them by every other plane which makes up that brush  
  
After finding each vertex's position spatially the uvs are calculated from the matching namespace.side.uaxis / vaxis  
The position, the unit-vector for each side's plane, the brush's colour in hammer & these uv coords are zipped together  
Assembled into the 44 byte vertex format passed to the GPU memory
```
3 FLOAT vertex_position  
3 FLOAT vertex_normal (1 FLOAT blend_alpha & 8 bytes padding for displacements)    
2 FLOAT vertex_uv  
3 FLOAT editor_colour  
```  
These vertices are sorted so that each unique vertex is only stored once per brush  
Indices referring to each vertex are then stored in a `GL_ELEMENT_ARRAY_BUFFER` which records a series of triangles resembling brushes  
However, sometimes a face is not recorded as a clean set of triangles so huge random triangles between brushes appear  
This is partly a symptom of drawing the entire `.vmf` with a single draw call, but it's also a result of being lazy when converting brushes to triangles  
  
This system could certainly use a lot of refinement and a clearer rendering pipeline to allow for hiding objects while editing, changing the geometry of brushes & drawing objects with different vertex formats (i.e. models)