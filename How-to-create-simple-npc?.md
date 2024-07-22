Creating simple mob looks like this - `var mob = entity.create("mobId",
 x, // double
 y, // double
 z, // double
 "SHEEP", // mob type
 "i", // display name
 false // do we need to display name? !! NOT WORKING AT THE MOMENT !!
)`

Creating simple NPC - `var mob = entity.npc(mobId",
 x, // double
 y, // double
 z, // double
 "Name", // NPC name
 false, // do we need to display name? !! NOT WORKING AT THE MOMENT !!
 ["textures/entity/npc/npc.png", // Texture. At the moment you need to put it into the jar file. We're fixing this aspect
"geo/steve.geo.json", // Model
"animations/npc.animation.json", // Animations file
1, // Speed
false // Can pickup items without quest
])`