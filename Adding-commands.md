In order to qualify as a command for Diplomat, the command file must have the certain properties:

* Must be a `.py` file.
* Must be within the `/data/commands` directory.
* Must have a string field each for `name`, `usage`, and `description`.
* Must have a function called `execute` which takes one parameter. This parameter will be a list of each part of the command issued by the user in ALL LOWERCASE, separated by spaces, and without the command name on the front.

The easiest way to access other parts of the game is by `import __main__` (refers to `Diplomat.py`).
* `__main__.active_board` refers to the game board in-use.
* `__main__.classes` is a dictionary of classes loaded by Diplomat, with the class name being the key. For example, an Army unit can be made using `__main__.classes['Army']()`.
* `__main__.loadable_classes` is a dictionary of classes that can be used in generating a game board, by their load query identifier (see the page on adding classes). It is unlikely that you will need to touch this dictionary, as its primary use is in the load command.