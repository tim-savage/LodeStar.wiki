`/lodestar bind <destination_name>`

Creates a LodeStar item from the item in the player's hand when the command is issued, linked to the named destination. This is the easiest way to create new LodeStar items, which may then be placed into shops or given to players.

Note: If the configuration option 'default-items-only' is enabled, then the bind command will only succeed when the item held by the issuing player matches the default material specified in the configuration file.

Required permission:<br>
`lodestar.bind` (child node of `lodestar.admin`)