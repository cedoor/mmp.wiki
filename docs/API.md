<a name="mmp_create" href="#mmp_create"><h2>Create instance</h2></a>

The library uses an OOP paradigm and allows you to create multiple instances.

<i>mmp</i>.<b>create</b>(<i>id</i>, [<i>options</i>])

Creates a mmp instance. Draw the mind map creating an svg element with the root node within the div element with id equal to the id string passed as parameter. You can optionally pass various options as the following example:

    var map = mmp.create("map", {
        fontFamily: "Arial, Helvetica, sans-serif",
        centerOnResize: true,
        drag: false,
        zoom: false,
        defaultNode: {
            name: "Default node name",
            image: {
                src: "",
                size: 60
            },
            colors: {
                name: "#787878",
                background: "#f9f9f9",
                branch: "#577a96"
            },
            font: {
                size: 16,
                style: "normal",
                weight: "normal"
            },
            locked: true
        },
        rootNode: {
            name: "Default root node name",
            image: {
                src: "",
                size: 70
            },
            colors: {
                name: "#787878",
                background: "#f0f6f5",
                branch: ""
            },
            font: {
                size: 20,
                style: "normal",
                weight: "normal"
            }
        }
    });
    
You can change these options later using the function [map.updateOptions](#map_updateOptions).

<a name="mmp_version" href="#mmp_version"><h2>Library version</h2></a>

<i>mmp</i>.<b>version</b>

Contains the version of the current used mmp library.

<a name="map_remove" href="#map_remove"><h2>Remove instance</h2></a>

<i>map</i>.<b>remove</b>()

Removes the map instance and the svg element of the mind map. 

<a name="map_new" href="#map_new"><h2>New map</h2></a>

<i>map</i>.<b>new</b>([<i>map</i>])

Creates a new empty mind map. If <i>map</i> is specified, creates a new mind map using mmp json structure. The <i>map</i> parameter must be a JSON-like object, [here](https://gist.github.com/cedoor/9f884ab0d7ad0550aa8edbc3326d6d05) an example. The function [map.exportAsJson](#map_exportAsJson) is available to obtain the json of a map.

<a name="map_zoomIn" href="#map_zoomIn"><h2>Zoom in</h2></a>

<i>map</i>.<b>zoomIn</b>([<i>duration</i>])

Zooms in the mind map. If <i>duration</i> (int, milliseconds) is specified, sets the duration of the zoom animation.

<a name="map_zoomOut" href="#map_zoomOut"><h2>Zoom out</h2></a>

<i>map</i>.<b>zoomOut</b>([<i>duration</i>])

Zooms out the mind map. If <i>duration</i> (int, milliseconds) is specified, sets the duration of the zoom animation.

<a name="map_updateOptions" href="#map_updateOptions"><h2>Update options</h2></a>

<i>map</i>.<b>updateOptions</b>(<i>property</i>, <i>value</i>)

Updates the option <i>property</i> (string, "fontFamily", "centerOnResize", "drag", "zoom", "defaultNode", "rootNode") with the relative value passed as parameter.

<a name="map_exportAsJson" href="#map_exportAsJson"><h2>Export as JSON</h2></a>

<i>map</i>.<b>exportAsJson</b>()

Returns a json with the structure of the current mind map.

<a name="map_exportAsImage" href="#map_exportAsImage"><h2>Export as image</h2></a>

<i>map</i>.<b>exportAsImage</b>(<i>callback</i>, [<i>type</i>])

Calls the callback passing the URI of the map image as parameter. The <i>type</i> (string) optional parameter is the standard MIME type for the image format to return. If you do not specify this parameter, the default value is a PNG format image.

<a name="map_undo" href="#map_undo"><h2>Undo</h2></a>

<i>map</i>.<b>undo</b>()

Allows to reverse the last one change.

<a name="map_redo" href="#map_redo"><h2>Redo</h2></a>

<i>map</i>.<b>redo</b>()

Repeats a previously undoed change.

<a name="map_center" href="#map_center"><h2>Center</h2></a>

<i>map</i>.<b>center</b>([<i>type</i>], [<i>duration</i>])

Places the root node in the middle of the map and sets the zoom to the original state. If <i>type</i> (string, "position" or "zoom") is specified, updates only the location or updates only the zoom. If <i>duration</i> (int, milliseconds) is specified, sets the duration of the center animation.

<a name="map_on" href="#map_on"><h2>Events</h2></a>

<i>map</i>.<b>on</b>(<i>event</i>, <i>callback</i>)

Calls the callback of the related event passing some parameters.

| Events         | Callback parameters |
| -------------- | ------------------- |
| create         | (nothing)           |
| center         | (nothing)           |
| undo           | (nothing)           |
| redo           | (nothing)           |
| exportJSON     | (nothing)           |
| exportImage    | (nothing)           |
| zoomIn         | (nothing)           |
| zoomOut        | (nothing)           |
| nodeSelect     | (node*)             |
| nodeDeselect   | (nothing)           |
| nodeUpdate     | (node*)             |
| nodeCreate     | (node*)             |
| nodeRemove     | (node*)             |

\*node properties:

    {
        id: string;
        parent: string;
        k: number;
        name: string;
        coordinates: {
            x: number;
            y: number;
        };
        image: {
            src: string;
            size: number;
        };
        colors: {
            name: string;
            background: string;
            branch: string
        };
        font: {
            size: number;
            style: string;
            weight: string
        };
        locked: boolean;
    }

<a name="map_addNode" href="#map_addNode"><h2>Add node</h2></a>

<i>map</i>.<b>addNode</b>([<i>properties</i>])

Adds a node in the map. The added node will be the child of the current selected node. If <i>properties</i> is specified, adds the node with those node properties.

Properties:

    {
        name: string;
        coordinates: {
            x: number;
            y: number;
        };
        image: {
            src: string;
            size: number;
        };
        colors: {
            name: string;
            background: string;
            branch: string
        };
        font: {
            size: number;
            style: string;
            weight: string
        };
        locked: boolean;
    }

<a name="map_selectNode" href="#map_selectNode"><h2>Select node</h2></a>

<i>map</i>.<b>selectNode</b>([<i>id</i>])

Selects the node with the <i>id</i> (string) passed as parameter or if the id is not specified returns the current selected node. 

<a name="map_deselectNode" href="#map_deselectNode"><h2>Deselect node</h2></a>

<i>map</i>.<b>deselectNode</b>()

Deselects the selected node. The deselection is the same as selecting the root node without highlighting.

<a name="map_updateNode" href="#map_updateNode"><h2>Update node properties</h2></a>

<i>map</i>.<b>updateNode</b>(<i>property</i>, <i>value</i>, [<i>graphic</i>])

Updates the node <i>property</i> (string, "name", "locked", "coordinates", "imageSrc", "imageSize", "backgroundColor", "branchColor", "fontWeight", "fontStyle", "fontSize", "nameColor") with the relative value passed as parameter. If <i>graphic</i> (boolean) is specified and is true, update only graphically the node.

<a name="map_removeNode" href="#map_removeNode"><h2>Remove node</h2></a>

<i>map</i>.<b>removeNode</b>([<i>id</i>])

Removes the selected node or if <i>id</i> (string) is specified, removes the node with the id passed as parameter.
