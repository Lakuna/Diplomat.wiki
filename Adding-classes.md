In order to qualify as a class for Diplomat, the command file must have the certain properties:

* Must be within a `.py` file.
* File must be within the `/data/classes` directory.
* Must extend at `DiplomatViewable`.

Classes which extend `DiplomatViewable` must meet the following requirements:
* Must contain a constructor which calls back to `super().__init__(names)`. `names` must be a list of strings which the player can use to refer to the object.
* Must implement a `view_string()` method. This is what the player will see when using the view command to refer to your object.

In order for an object to be loadable by Diplomat (able to be used in creating maps), is must extend `DiplomatLoadable`. Note that `DiplomatLoadable` extends `DiplomatViewable`, so the points listed above also apply to these classes.
* Class must contain a static field called `load_from_query_identifier`. This can be any string, but it must not conflict with any other loadable class.
* Must contain a constructor which calls back to `super().__init__(board, identifier, names)`, where `board` refers to the game board which the object is being loaded on to, `identifier` refers to the loading identifier of the object (see the page on creating maps), and `names` is a list of names by which the player can refer to the object.
* Must contain a method `init_relationships()`. This method is called on all loaded objects AFTER all objects on the map have been loaded. This is useful for defining any relationships between the object and other game pieces.
* Class must contain a static method `load_from_query(board, identifier, query)`, where `board` refers to the board the object is being loaded on to, `identifier` refers to the loading identifier of the object, and `query` refers to the loading string of the object in the map file (see the page on creating maps), not including the load query identifier. This method is called by the map loader to initially create the objects, and it must return an instance of its class.