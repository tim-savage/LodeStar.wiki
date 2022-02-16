`/lodestar set <destination_name>`

Creates a LodeStar destination at the issuing players current location with the given name. The direction and elevation that the player is looking are also recorded, and teleporting players will arrive facing the same direction and elevation.

Spaces are allowed in destination names, as are color and formatting codes. Capitalization and formatting are preserved for display purposes, such as all player messages, but internally the plugin generates a unique key for each destination by stripping any color or formatting codes, replacing spaces with underscores, and converting all letters to lowercase. Therefore, any new destination name cannot be a case-insensitive match with an existing destination. Valid formating codes may begin with either the section symbol (§) or ampersand (&).

Overwriting an existing destination requires the `lodestar.set.overwrite` permission, which is also given with the `lodestar.admin` node. 

Required permission:<br>
`lodestar.set` (child node of `lodestar.admin`)<br>
`lodestar.set.overwrite` (child node of `lodestar.admin`)