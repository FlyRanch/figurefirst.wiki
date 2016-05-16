Needed:
- Website
- Better handling of svg transforms - particularly with on the input parsing.
- Inkscape tools for decorating the svg file.
- Unit tests? maybe a bit overkill

Food for thought:
- Change the name to FiFi, FyFy? Would we do this just in the xmlns scope or for the entire project? 
- How to specify more complicated objects - xml tags, attributes?
    - possibilities: pass attributes as kwargs to python function (maybe class constructor). This might simplify things a bit, but a limitation is that many graphical attributes are more naturally specified using the drawing tools: facecolor, linestyle ect. It would also be nice to be able to see the name of an object without needing to refer to the xml editor.