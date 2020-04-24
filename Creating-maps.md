In order to qualify as a map for Diplomat, the command file must have the certain properties:

* Must be within a `.diplomap` file.
* File must be within the `/data/maps` directory.
* Must contain only LOWERCASE alphanumeric characters. Objects defined in lines containing other characters will be inaccessible to the player.

Diplomat maps are created line-by-line. In order to create a valid line, follow the steps below:
* Lines beginning with a pound (#) are ignored, which is useful for writing comments within the map.
* Empty lines are ignored, which is useful for grouping declarations.
* Each element on a line must be separated by a space.
* Elements that must be lists must be surrounded by square brackets, separated from the contained elements by a space. For example, a list containing the numbers from one to five would look like `[ 1 2 3 4 5 ]`. If the list is empty, fill it with a single hyphen (`[ - ]`), or it will not load. Hyphens can be included at any point in a list without modifying the list, which can be useful for grouping identifiers (`[ 1 2 3 4 5 ]` is equivalent to `[ 1 - 2 3 - 4 5 ]`).
* The first element in a line must be a unique identifier for that object. I recommend just using numbers or simple, unique names for each object.
* The second element in a line must be a valid load query identifier. A number of these are included with Diplomat, but others may be included in mods by other authors. Usage on included loadable objects is listed below, but you must get usage of modded objects from the mod creator.
* After the second element, the parts of a line vary depending on the type of object being created. If an element in the query is null (doesn't exist - such as when a territory starts with no owner and you're required to mark an owner for that territory), a single hyphen can be used to skip that element.

Load query identifiers included with Diplomat and their usage:
* `n [ names ] [ productive_territories ]` is used to create a nation. `names` contains all ways in which the player can refer to the nation (i.e. using the view command), and `productive_territories` contains identifiers for territory objects on the map which the nation can use to produce units. Example from europe.diplomap: `1 n [ i italy ] [ 52 59 77 ]` (creates the Italy nation, which has a unique identifier of `1`, can be called either `i` or `italy` by the player, and can produce units out of Naples (`52`), Rome (`59`), and Venice (`77`)).
* `w [ names ] owner_identifier [ adjacent_territory_identifiers ] is_supply_center` is used to create a water territory. `names` contains all the ways in which the player can refer to the territory, `owner_identifier` refers to the nation which owns the territory in the beginning of the game, `adjacent_territory_identifiers` contains identifiers for territories which are directly adjacent to this one, and `is_supply_center` must be exactly either `t` (for "true") or `f` (for "false"), referring to whether or not the territory is a supply center. Example from europe.diplomap: `8 w [ adr adriatic adriaticsea ] - [ 10 13 38 73 77 ] f` (creates the Adriatic Sea territory, which has a unique identifier of `8`, can be called either `adr`, `adriatic`, or `adriaticsea` by the player, is not owned by any player in the beginning (`-`), and is adjacent to 5 territories).
* `l` and `h` follow the same usage as `w`, except that they define land and hybrid territories, respectively.
* `a owner_identifier location_identifier` is used to create an army. `owner_identifier` contains the identifier of the nation which owns the unit, and `location_identifier` contains the identifier of the territory which the unit is on. Note that neither of these values is nullable (cannot be replaced with a hyphen to skip). Example from europe.diplomap: `83 a 1 59` (creates an army owned by Italy (`1`) on Rome (`59`)).
* `f` follows the same usage as `a`, except that it defines a fleet instead of an army.