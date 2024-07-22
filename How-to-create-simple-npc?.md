Creating simple mob looks like this - `var mob = entity.create("mobId",<br>
 x, // double<br>
 y, // double<br>
 z, // double<br>
 "SHEEP", // mob type<br>
 "i", // display name<br>
 false // do we need to display name? !! NOT WORKING AT THE MOMENT !!<br>
)`<br>

Creating simple NPC - `var mob = entity.npc(mobId",<br>
 x, // double<br>
 y, // double<br>
 z, // double<br>
 "Name", // NPC name<br>
 false, // do we need to display name? !! NOT WORKING AT THE MOMENT !!<br>
 ["textures/entity/npc/npc.png", // Texture. At the moment you need to put it into the jar file. We're fixing this aspect<br>
"geo/steve.geo.json", // Model<br>
"animations/npc.animation.json", // Animations file<br>
1, // Speed<br>
false // Can pickup items without quest<br>
])`<br>