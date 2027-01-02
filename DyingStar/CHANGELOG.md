# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0-dev.202701021402] - 2027-01-02

### Added

- **PlanetTech**: A ship that flies into a forest breaks the trees it has the strength for, and the bigger ones stop it. The broken trees stay down, for every player.
- **PlanetTech**: A "Ray tracing" graphics option (Off, Low, High), off by default: for graphics cards with ray tracing, what the sun, the lamps and the screens light lights what is around it in its turn, indoors, in the streets and under the trees.

### Changed

- **PlanetTech**: Tarsis IV takes up to 1 GB less video memory: the ground is stored in a lighter form, and a forest you have left no longer stays in memory.

## [0.2.0-dev.202701020113] - 2027-01-02

### Fixed

- **Vehicles**: When you take the teleporter in a vehicle to a place another server runs, you and your passengers arrive seated in it, instead of the vehicle leaving without you.
- **Buildings**: The teleporter can take you to a space station that another server runs.
- **Buildings**: The teleporter always sets you down in front of the village's teleporter, no longer inside its depot when nobody is near the village.
- **Buildings**: The game no longer crashes when you leave a village and another one appears, after a teleport for example.

## [0.2.0-dev.202701011321] - 2027-01-01

### Added

- **Interface**: The Credits page names Quaternius, who made part of the characters' animations.

### Changed

- **Performance**: The first launch, and the first one after an update, prepares many more effects: it takes a few minutes longer, and the count on the loading screen is now exact.

### Fixed

- **Performance**: The game no longer freezes for several seconds the first time you come across a river, a jungle or other scenery.
- **PlanetTech**: The forest no longer stays black once a storm has passed, or in the morning while a moon is still up.
- **PlanetTech**: Rocks take up to five times less video memory, and the game no longer keeps the rocks and plants of the planet you left: a help for cards of 6 GB.

## [0.2.0-dev.202612311735] - 2026-12-31

### Added

- **Interface**: The teleporter lists 18 sights of Tarsis 3: coloured mountains, crystal fields, canyons and dunes.
- **PlanetTech**: Fallen corundum lies at the foot of the canals' walls on Tarsis 3's plateau: a heap to climb, with broken blocks and stones on it.
- **Player**: When you stand still with a crate at your feet, your character bends down to pick it up, and lays it back on the ground the same way. Moving ends the gesture at once.
- **Player**: New emote, "Now we are free": your character walks by itself and you steer with the mouse.
- **Player**: Characters who stand still look to one side or the other, put a hand behind their head or fold their arms, with moves filmed by the team.
- **Social**: Villages can have laws: bad parking, damage or theft may cost you credits or reputation.
- **Interface**: The tablet has a Laws page: the laws of the village you are in, and your own offences.
- **Interface**: A warning tells you what is wrong, how long you have to put it right and what it will cost.
- **Props**: Somebody else's crate can be stolen, after a warning. Put it back in time and it costs you nothing.
- **Props**: Stolen goods are pointed out before you pick them up.
- **Economy**: Bringing back a stolen or abandoned crate can earn you a reward.
- **Audio**: Two radios on the DataPad: hold a key to speak to your squad or to your corporation's command, wherever they are.
- **Audio**: Tune each radio to the channel you want, including those your corporation makes for its ranks.
- **Audio**: Whisper, speak or shout: one key changes how far your voice carries, and waves beside the microphone show it.
- **Audio**: Silence a player for yourself by looking at them; the players you blocked are silent too.
- **Audio**: Call a contact from the DataPad, however far they are.
- **Interface**: If you belong to several corporations, choose in the DataPad which one the chat uses.
- **Buildings**: Villages are inhabited: people work, stroll, go home at night and run for shelter from a storm.
- **Buildings**: Refugee convoys: some people leave a village on foot, others arrive and queue to register.
- **Buildings**: ARES guards patrol the villages and check papers.
- **Social**: Speak to anyone you look at: they answer, remember you and introduce their relatives.
- **Social**: Villagers tell the real news of their village.
- **Interface**: What people say is shown in subtitles, with ready-made answers to pick with the mouse or the arrows.
- **Audio**: People mumble as they speak, and crowds can be heard.
- **Vehicles**: Trucks drive through the villages.

### Changed

- **PlanetTech**: Tarsis 3's biomes melt into each other over hundreds of metres, in patches, with no line nor step in the ground.
- **PlanetTech**: The floor of the plateau's canals takes the colour of the corundum around it.
- **Player**: Characters walk with a stride filmed by the team, which gets longer as they go faster.
- **Player**: Characters carry crates with their fingers under the bottom edge.
- **Props**: A crate is laid down the way you hold it, or lined up with the crate next to it.
- **Interface**: "Yes" and "No" are now at the bottom of the emote wheel.
- **Economy**: Where the law punishes it, a depot buys a stolen crate, at the seller's risk.
- **Buildings**: Where the law punishes it, you can use the furniture of somebody else's home, after a warning.
- **Audio**: Voices sound like the place you are in: walls, caves, mines, vehicle cabs and thin air change them.
- **Audio**: Steps, doors, tools, crates, engines and machines are muffled by walls and ring in the place they are in.
- **Audio**: A player under a sanction loses their voice in game until it ends.
- **Controls**: The repair wrench follows the key you chose instead of always the left mouse button.
- **Social**: People stay strangers until they tell you their name, and no name floats over heads any more.
- **Social**: A line is heard by those near you; the chat on the left is a shout that carries further.

### Fixed

- **PlanetTech**: The wall that ends a canal of the corundum plateau is made of the canal's rock.
- **PlanetTech**: Nova's game view opens again.
- **Player**: Characters no longer stoop when they turn on the spot, and a fast turn no longer twists one of their legs.
- **Player**: The feet of a character who stops walking no longer jump.
- **Mining**: The ore put in a crusher or a refinery is no longer lost when the server restarts.
- **Audio**: Two players who log in at the same moment no longer risk never hearing each other.
- **Audio**: Voices arrive much sooner after they are spoken, and are no longer lost for good when players part and meet again.

## [0.2.0-dev.202612310147] - 2026-12-31

### Added

- **Vehicles**: Hard crashes crush a vehicle's body around what it hit, and its wheels, doors and collisions follow.
- **Vehicles**: Doors torn off in a crash fall to the ground, and broken windows burst into pieces.
- **PlanetTech**: Tarsis 4 is a living planet: oceans, rivers, jungle, savanna, forests, mountains and real weather.
- **Interface**: The teleporter lists the sights of Tarsis 4: waterfalls, marshes, lakes, forests, coast and mountains.
- **PlanetTech**: A dense jungle, an autumn-coloured temperate forest with clearings, and savannas and meadows of real blades of grass that bend in the wind.
- **PlanetTech**: Sandy beaches with driftwood, dune grass and coconut trees.
- **PlanetTech**: Eight kinds of Earth-like mountains with carved valleys, screes and wooded slopes.
- **PlanetTech**: Granite kopjes on the savanna, and limestone towers covered in plants in the jungle.
- **PlanetTech**: Rivers that run down to the sea in beds of their own, with rapids, waterfalls, mist and rainbows, and a cave to find behind the water.
- **PlanetTech**: Turquoise marshes and lakes, with roots, islands and floating leaves.
- **PlanetTech**: Oceans with real waves raised by the wind, foam, spray, and surf that breaks on computed beaches.
- **Player**: You can wade, swim on the waves and dive, with the light of the surface above you.
- **Props**: Crates, vehicles and ships float, drift, fill with water and sink.
- **Weather**: Planets with water have real weather: volumetric clouds you can fly through, rain, thunderstorms with lightning, and sunbeams between the clouds.
- **Weather**: A rare giant cyclone, visible from orbit, with a calm eye. Its wind pushes walkers, vehicles and ships.
- **PlanetTech**: Tarsis 3's sand desert: a new cream sand rippled by the wind, with crystals in the hollows, that turns purple in the evening and glows faintly at night.
- **PlanetTech**: Tarsis 3's canyons: walls of real broken rock, with worn beds, hollows and overhangs, solid for players and vehicles.
- **PlanetTech**: Tarsis 3's crystal fields: a ground of milky and blue-green shards, crystals from a few centimetres to 20 m, with their collision, that turn red and purple as the star sets.
- **PlanetTech**: Nova: evening colours for a ground's stone, following the planet's own atmosphere, and softer edges for its patches.
- **PlanetTech**: Tarsis 3's corundum plateaus: broken crystal rock in the ground's own colours, canal walls in relief and great blocks, with their server collision.
- **PlanetTech**: Mountains of giant crystals on the corundum plateaus, each in the colour of the plateau it stands on, with a worked passage from the plateau and to the grey rock.
- **PlanetTech**: Tarsis 3's dust sea flows around the cliffs and stops at the coast; the inland canals are dry.
- **PlanetTech**: Tarsis 3 from an orbit: currents in the dust sea, a blue rim, colour zones that blend into each other.
- **Graphics**: Seen up close, hair and beards are drawn hair by hair: in the character creator, in mirrors and on the people next to you. A graphics option turns it off.
- **Player**: Everyone has a complexion of their own: redness, shadows under the eyes and an uneven tone that change with age, skin tone and origin.
- **Player**: New eye make-up in the character creator: eye shadow, a line over and under the eyes, mascara, and also a foundation and a blusher.
- **Player**: New settings in the character creator: a rosier or paler complexion, blemishes, thread veins, scars and enlarged pores, dark brown, hazel and amber eyes, the density, thickness and tail of the eyebrows, and a grey of their own for the beard and the eyebrows.
- **Player**: Before making a character from a photo, the game shows the sex and the age it reads on it, and you can correct them.
- **Player**: Lips follow what is said, by voice or in a character's lines, and faces are never quite still.
- **Player**: Characters stand on slopes, stairs and moving vehicles with both feet on the ground.
- **Player**: Non-player characters and the shuttle's passengers look at whoever speaks or comes up to them.
- **Player**: A character's hand goes to the door, button or console it uses.
- **Vehicles**: Characters standing by a vehicle lift's railing rest a hand on it.

### Changed

- **Graphics**: The system's star is drawn from its real size and temperature, the same from the ground, from orbit and up close.
- **Performance**: Fewer hitches while the ground ahead of you is being fetched, and when you climb or descend fast.
- **PlanetTech**: The sand desert's dunes have sharp winding crests and real slip faces, the same for players and for the server.
- **Mining**: Breaking a mine's wall now throws real chips of rock, dust and sparks, and rubble gathers at its foot.
- **PlanetTech**: A canyon's rock is the one of the ground it is cut in, instead of the same beds all over the planet.
- **PlanetTech**: Rocks and plants are laid up to twenty times faster on every planet, so they are ready sooner around a player on the move.
- **PlanetTech**: The server stays smoother when players reach an area nobody has visited yet.
- **PlanetTech**: Nova: small scattered objects seen from close only are drawn in smaller blocks.
- **PlanetTech**: Tarsis 3's ground is prepared several times faster on the server, and is the same to the bit on Linux and Windows.
- **PlanetTech**: The ground of the planets is drawn faster when ambient occlusion or screen-space reflections are on.
- **Player**: A character made from a photo or the webcam now comes from the photo alone: nothing of the character open in the creator is kept.
- **Player**: Characters made from a photo look more like it: face, complexion, lines, haircut, beard, eyebrows and make-up, also when the head is turned, the light is dim, or the person smiles or wears glasses. Making one takes about 15 seconds.
- **Player**: Random faces look like real people: their features go together, and their eyebrows, hair, eyes and skin suit their age, sex and origin.
- **Player**: In the character creator, changing the sex, the age or the origins keeps the same person instead of deforming their face.
- **Player**: Characters met in the game, and players who never set their character, get a new face once. Saved characters keep their settings, and are drawn better.
- **Graphics**: Hairstyles sit better on the head, with natural partings, hairlines, fringes, ponytails, coily hair, shaved sides and baldness.
- **Graphics**: Eyebrows, eyelashes, beards and stubble have been redrawn from real portraits.
- **Graphics**: Up close, skin shows its pores and its fine lines, and wrinkles differ from one person to the next and deepen when a face smiles or frowns.
- **Player**: Facial expressions, eyes, eyelids, teeth and necks look more natural.
- **Player**: The dimple of the chin looks like one, and shows from the first steps of its slider.
- **Player**: Characters hold crates, drills and wrenches in their hands.

### Fixed

- **Interface**: A teleporter trip to a mountain now ends on its rock instead of under it.
- **Graphics**: The ground of the planets is drawn as fast as before again: it had slowed down with the latest terrain changes.
- **Graphics**: Meadow, forest and lunar grounds are no longer nearly black in full sunlight.
- **PlanetTech**: Heights are now right where the large faces of a planet's map meet.
- **PlanetTech**: A damaged piece of the map is fetched again instead of leaving a bare patch of ground at every session.
- **Mining**: The mining tool no longer sinks into the wall it drills.
- **PlanetTech**: At sunset, the star's glow no longer shows in front of the rock that hides it.
- **PlanetTech**: Large massifs: the fine ground and its collision are now where the player stands, one no longer walks through the mountain far from its centre.
- **PlanetTech**: Smoother return to the ground after a fast flight, and no more white holes along the canals.
- **PlanetTech**: The corundum plateaus no longer carry the medium boulders that stopped vehicles: small stones, and fewer great blocks.
- **Graphics**: The lines, the pores and the folds of the skin are lit the right way up: they looked raised instead of hollow.
- **Graphics**: The shaded side of a face is no longer orange, dark skins, lips and the whites of the eyes are no longer too red, and brown skins no longer look grey.
- **Graphics**: White and fair hair no longer sparkles when the camera moves, and very short hair seen from a few metres is no longer a few black specks on a bare head.
- **Graphics**: There is no white line along the ears and the cheeks any more when a light stands behind a character.
- **Graphics**: Collars, sleeves and shorts no longer leave holes in the skin, and skin no longer shows through the cloth.
- **Player**: Characters' feet no longer slide when they walk sideways, crouch, crawl or carry a crate.
- **Player**: Seated characters' hands rest on their thighs instead of sinking into them.
- **Player**: Your hair moves in the mirror as it does on your head, and eyelashes go down with the eyelids.
- **Player**: Portraits straight from a phone come in upright: the game took them lying on their side, and found no face.
- **Player**: In the character creator, Esc closes the photo window only, no longer the whole creator with it.
- **Player**: In the character creator, random draws with the age locked give hair and skin of that age.

## [0.1.0] - 2026-12-30

## [0.1.0-rc.1] - 2026-12-29

## [0.1.0-dev.202612290826] - 2026-12-29

### Changed

- **Mining**: The rock of the village mines looks raw and dull instead of polished, and the blocks that fall from a wall have sharp edges and keep its colour.
- **Mining**: In the mines, a cut rock shows as much gold as it holds: the richer the rock, the more gold on its cut faces.
- **Performance**: Going down a mine that has already been dug no longer makes the game stutter for several seconds.
- **Performance**: Walking through a village is smoother: mission kiosks, dented trucks, shelves, lifts and home interiors cause fewer hitches.
- **Performance**: Going down a mine full of cut rocks no longer drops the frame rate as much: the pieces are shaped in the background.
- **Performance**: Rocks, crates and other loose objects lying still no longer all start moving when you come near: they stay at rest until something touches them.

### Fixed

- **PlanetTech**: Rocks no longer float beside the roads and railways dug into a slope: they stand on the cutting's walls.
- **PlanetTech**: Big rocks no longer lie across the roads.
- **Interface**: The wrist DataPad no longer beeps in a loop for simple information, such as a slow arrival in the world.
- **Economy**: The corporation payroll shows how many members were paid and how much, or that no one could be paid.
- **Interface**: The creator of a mission is told when a player accepts it, and players are shown by name rather than by a code.
- **Weather**: Hair, volcano smoke and glows, and dust devils fade into dust seas and storms like everything else.
- **Interface**: The wrist DataPad's screen no longer shakes or slides while you read it.
- **Star map**: The map's scale, markers, weather and pointer no longer flicker, and the map no longer slows the game down.
- **Star map**: The map no longer shows a dark square under the player.
- **Star map**: The vehicle to repair is orange on the map, before and after accepting the mission, and Locate centres on it.
- **Star map**: Ships have their icon on the map.
- **Player**: The head torch no longer swings with every step and turn: it only follows your view, with a slow breath.
- **PlanetTech**: Railways, graded roads, bridges and the ground beside them are now the same for the server and every player, whatever order the map downloads in.
- **PlanetTech**: No more bridges laid over whole ground after a start with nothing downloaded yet, and bridges that come late now appear for the players too.
- **Performance**: Walking through a village no longer freezes your character for a moment every two seconds.
- **Mining**: What lay on a rock that is picked up or cut now falls instead of staying in the air.
- **Social**: The text chat and notifications reconnect on their own after a lost connection, instead of staying silent until the game is restarted.

## [0.1.0-alpha.2] - 2026-12-22

## [0.1.0-dev.202612221207] - 2026-12-22

### Added

- **Graphics**: New graphics option for skin translucency. Turned off, the game needs about 2.6 GB less memory (RAM), for slightly less soft faces up close. It is off in the Low and Medium presets: if you already use one of them, select it again, then restart the game.
- **Vehicles**: New graphics option for the refresh rate of the truck's mirrors and reversing camera, from 1 to 30 images per second: lower gives more frames per second in and around trucks.

### Changed

- **Performance**: Dispensers at rest and the placement marker of carried crates take less processor time.
- **Performance**: Moving over open ground takes less processor time: distant terrain is no longer searched for rocks to draw.
- **Performance**: The light of the sky and the sun takes less processor time, with the same picture.
- **Performance**: Waking up at home no longer waits for the furniture of the neighbouring buildings: the loading screen is shorter.
- **Performance**: Characters seen from afar cost less to draw: more frames per second in a crowd.
- **Performance**: The haze laid over smoke, dust walls and hair costs less processor time each frame.
- **Performance**: A mirror no longer reflects through walls: only the mirror of the home you are in does, which saves a second drawing of the scene near other homes.
- **Performance**: The planet's ground costs less to draw when you are on foot, with the same look.
- **Performance**: Far bridges and village fences no longer weigh on collision checks around you.
- **Performance**: Mountain massifs cost less to draw when you fly over them or come near, and less work to build when you arrive, with crests a little less jagged from afar.
- **Performance**: The game runs faster indoors and in the first minute after arriving: the sky, the faces and the weather shelter of buildings do less work every frame.
- **Performance**: Arriving in a village causes a shorter freeze while the game works out where the buildings shelter from the weather.
- **Performance**: The game spends less time on collision checks around other players, parked vehicles and tools put away.
- **Performance**: A vehicle appearing near you no longer causes a short freeze while its doors are prepared.
- **Interface**: The preprod and the release versions of the game now keep their settings, logs and downloaded data apart, so one no longer reuses the other's. After this update, your settings start from their defaults once.

### Fixed

- **Performance**: Pressing F10 by mistake no longer freezes the game for half a minute.
- **Performance**: The game no longer freezes while entering the world on computers with few processor cores.
- **PlanetTech**: The rock of the Dying Mountain massifs no longer slides and stretches underfoot when walking, and is sharper up close.
- **Performance**: Driving across a bridge no longer freezes the truck for a few seconds when a mining field appears nearby.
- **Performance**: The short freeze in the middle of a bridge, once per session, is gone.
- **Graphics**: A lamp that appears while your character moves into a building or a vehicle now casts its shadow like the others, within the shadow budget.
- **PlanetTech**: A truck that leaves the road drives back onto it: the road's edge is a gentle ramp instead of a small wall that broke its wheels.
- **PlanetTech**: Roads and tunnels no longer show a crack across them where two pieces of terrain meet.
- **Player**: The first-person view is at your character's eyes, whether they are short or tall: it was too low on foot and much too low in a seat.
- **Player**: Getting out of bed, the view rises with your character instead of staying on the floor.
- **Player**: Looking down, at a wall or to the side in a seat, you no longer see inside your own collar.
- **Graphics**: The game no longer logs rendering errors when a mine goes out of range or when it quits.
- **Mining**: A mine's hole stays open after the mine goes out of range.
- **Graphics**: The game no longer fills its log with rendering errors while a moon is in view.
- **Vehicles**: Other players seated in a vehicle are shown in their seat, no longer sitting beside the door.

## [0.1.0-alpha.1] - 2026-12-18

## [0.1.0-dev.202612181005] - 2026-12-18

### Added

- **PlanetTech**: Shore cliffs: the terrain, the fine mesh, the wall and its server collision for cliffs along the corundum plateaus' shores of Tarsis 3, with rock slabs up to the lip. Their lines come from the map (QGIS layer `shore_cliff`, exported with the canyons and cliffs).
- **Interface**: At the first launch and after an update, the game compiles its shaders before the menu, showing how many are done. This takes a few minutes and can be skipped.
- **PlanetTech**: Cliffs on the Dying Mountain massifs: ten rock pieces (bands, spurs and overhangs) laid against their steepest walls.
- **PlanetTech**: Nova: a scatter layer can be given a minimum slope, to lay pieces of cliff on a massif's walls.

### Changed

- **Performance**: Much shorter freezes between the main menu and the arrival intro: the planet is prepared in the background while the menu shows.
- **Performance**: The arrival intro's trip is smoother: volcanoes too far away to be seen or heard no longer slow the game down.
- **Graphics**: New faces aboard the shuttle of the arrival intro: most of the passengers have been replaced.
- **Performance**: The arrival intro starts sooner after entering the universe, above all from the second launch on. The terrain cache is rebuilt once after this update.
- **Performance**: The arrival intro starts sooner after entering the universe the first time, with fewer freezes on processors with four threads.
- **Performance**: The arrival intro freezes less on processors with few cores, above all the first time it is played.
- **PlanetTech**: The rock of the Dying Mountain massifs is more varied and realistic: broken faces and blocks, ledges, cracks with real depth and shadows, and a palette for each massif.
- **PlanetTech**: The "Ground quality" option on Medium now also lightens the rock of the massifs.

### Fixed

- **PlanetTech**: Scatter no longer floats in front of a shore cliff's wall.
- **Weather**: The village siren no longer sounds for days on end: it only warns of dust walls.
- **Performance**: On computers with few processor cores, the game could freeze for good at the end of the arrival intro.
- **PlanetTech**: On a first visit, some mountain massifs could stay incomplete when their data arrived late.
- **Performance**: Some of the planet's terrain seen from orbit was computed again at every launch instead of being kept in the cache.
- **Performance**: On processors with few cores, the game could freeze for good during the arrival intro.
- **Performance**: On processors with four threads, the game could freeze for good while loading or during the arrival intro.

### Security

- **Social**: The text chat now uses an encrypted connection.

## [0.1.0-dev.202612152012] - 2026-12-15

### Changed

- **Performance**: The colour of Sandbox's dust sea is now downloaded with the planet: the game no longer spends minutes of processor time working it out.

### Fixed

- **Weather**: Parts of Sandbox's dust sea could take the wrong tint.
- **Graphics**: The canals of the corundum plateau now show on the whole ground of Tarsis 3, far away too, without gaps of sky at their ends.
- **PlanetTech**: The corundum plateau's rocks no longer stand on the mountain massifs of Tarsis 3.
- **Player**: The game could stay frozen on "Loading the Universe…" when entering the universe from the animated main menu.
- **Player**: New players could be sent back to the menu with error 1337 instead of appearing in their apartment.

## [0.1.0-dev.202612150904] - 2026-12-15

### Added

- **PlanetTech**: Dying Mountain volcanoes: a volcano can now be a fully procedural edifice with crater, breached rim, collapse scar and gullies, tunable per volcano in QGIS.
- **PlanetTech**: Dying Mountain chains: a ridge line can now grow into a mountain chain with crests, spurs, valleys, piedmont and scree, in five rock families chosen by region.
- **PlanetTech**: Fine relief mesh for Dying Mountain volcanoes and chains, detailed down to a few metres near the player, with the server colliding on the same triangles.
- **PlanetTech**: Sand dunes computed in the relief (crests, slip faces, corridors) for biomes that enable `dune_fields`; enabled on the corundum sand desert.
- **PlanetTech**: Canyons and cliffs: canyon lines drawn in QGIS are now carved into the ground with stepped walls, benches, side canyons and a flat floor, their strata coloured by altitude; cliff lines sharpen escarpments.
- **PlanetTech**: Tarsis 3 biomes: rocky desert, corundum sand desert, dusty plain, raw mountain and volcanic basalt get their own ground and 79 new rock, dune and scree models; canyon floors get fallen blocks, cobbles and dried mud.
- **PlanetTech**: Nova: ground tint, fine grain and sun glints; scatter layers can face the prevailing wind, be evenly spaced, or be kept to canyon floors.
- **PlanetTech**: Dying Mountain massifs: a mountain range drawn in QGIS can now be a whole mountain block with branching ridges, summits, valleys, buttresses and inner plains, its rock tinted by the biome around it; volcanoes can stand inside a massif.
- **PlanetTech**: Nova: scatter layers can be laid at the foot of a massif's walls, on its slopes or on its crests.
- **PlanetTech**: QGIS: `relief` field on ridges and volcanoes, shape settings for Dying Mountain volcanoes, and a "Canyons et falaises" export.
- **Player**: Character creator: three new face sliders, for the eyebrows' height, the eyelids' opening and the nose's width.
- **Player**: Character creator: lips can wear a colour, from natural shades to lipstick, and eyebrows a shade of their own, lighter or darker than the hair.
- **Vehicles**: The first entry into the universe arrives aboard an ARES transfer shuttle, from orbit down to the mining village M0001.
- **Vehicles**: Spaceship engines leave light trails that grow with the thrust.
- **Interface**: The introduction can be replayed at the next entry into the universe from the general settings.
- **Player**: Twelve more haircuts in the character creator: pixie cut, undercut, quiff, mohawk, short coils, shoulder length, long with a fringe, long swept back, long wavy, long curly, top bun and messy bun.

### Changed

- **Performance**: The arrival on Tarsis 3 no longer freezes for seconds at a time on a fresh install: distant terrain, volcanoes, dust walls, dunes and weather are prepared in the background.
- **PlanetTech**: Distant terrain appears 2 to 4 times faster, and the ground under the arrival village is ready on landing.
- **PlanetTech**: Ground cracks now stay 600 m away from Dying Mountain volcanoes.
- **Player**: Character creator: a face made from a photo or the webcam is closer to the person: skin tone, eye colour, haircut and hair colour, eyebrows, wrinkles of the chosen age and the width of the jaw.
- **Graphics**: Eyes catch the light: a visible highlight on the cornea, a brighter white and a more natural iris colour.
- **Graphics**: Eyebrows are as full as real ones instead of a thin pencil line.
- **Graphics**: Faces age more like real ones: older women keep a woman's face, lips and mouth thin less, and forehead wrinkles are softer.
- **Graphics**: Skin has more life: a shaven beard's shadow on dark-haired men, lips with their own shine, warmer shadows and age spots.
- **Graphics**: Hair has short hairs along the hairline and a tint that varies from one hair to the next.
- **Graphics**: Random faces differ more from one another: each gets a mouth and eyes of its own.
- **Graphics**: Older faces show their wrinkles in every light, where they only showed as thin shiny lines.
- **Graphics**: Greying hair, beards and eyebrows are salt and pepper, white hairs among coloured ones, instead of one flat grey.
- **Graphics**: People no longer all turn grey at the same age: some are white at fifty, others still dark at sixty.
- **Graphics**: Fewer random characters wear a fringe: about one woman in four and one man in eight, as in real life, where nearly all had a short one.
- **Graphics**: Faces look closer to real ones: skin with pores and a natural shine, redrawn wrinkles, less painted lips, eyes shaded by their lids, a more relaxed expression at rest, and features that change shape with age.
- **Graphics**: Curly, wavy and long hair is drawn in round curves instead of straight segments.

### Fixed

- **PlanetTech**: The game could crash with a grey screen when arriving on Tarsis 3.
- **Server**: New players could wait forever to join when a village they were sent to was asked for while the server was still loading.
- **Player**: Character creator: a face made from a photo kept the build of the default body, and a faint stubble could come out as a beard with no hair.
- **Graphics**: Black hair looked dark grey, like every dark head of hair: it is now black, with its highlights.
- **Graphics**: Lips were a dark brown red on everyone: they are now a natural pink.
- **Player**: Character creator: a buzz cut on a photo came out as a 2 cm crop: it now stays a buzz cut.
- **Player**: Character creator: a photo of a man with short or thinning hair could come out with long hair combed back: it now gives a short cut.
- **Graphics**: Most random men had long hair and one in five wore a bun: they now mostly wear short hair.
- **Graphics**: One eyebrow style was only half a brow: it now has the length of the others.
- **Graphics**: Under the indoor LED lamps, faces looked carved, hair lost its shine and white eyebrows turned grey: skin and hair are now lit there as under any other lamp.
- **Graphics**: Up close, curly hair was drawn in broken zigzags: its curls are now round.
- **Graphics**: A white, grey or blond stubble looked like a grey mask painted round the mouth: it now shows as fine light hairs on the skin.
- **Graphics**: A beard came off the neck when the head turned, leaving bare patches under the ear and hairs floating beside the neck: it now follows the skin.
- **Graphics**: A stubble no longer grows on the ear, and a moustache starts right under the nose.
- **Graphics**: A dark stubble looked like a dark patch painted over the lip and chin: it now shows as short hairs on the skin.
- **Graphics**: A dark or blond beard turned white on the side the light came from: it now keeps its colour.
- **Graphics**: A moustache's hairs lay across the lips and stuck out past the corners of the mouth: it is now trimmed along the lip, and beard hairs are finer.
- **Graphics**: A buzz cut looked like a black cap painted on the skull: the skin now shows between the short hairs, more of it the shorter the cut.
- **Graphics**: With a parting, a fringe was a few strands across a bare forehead: it now covers the forehead.
- **Graphics**: Short hair was sparse tufts over a visible skull: it is now a full head of hair.
- **Graphics**: Loose hairs drew broken lines across the forehead, like cracks: they are now short curved wisps at the hairline.
- **Graphics**: Wavy hair looked woven, its strands crossing each other: it now falls in waves.
- **Graphics**: A fringe was a few stiff strands that did not move in the wind: it is now full and bends with it.
- **Graphics**: Mid-length hair stood out from the head in wings, and some random characters wore a long mohawk standing all round: it now falls beside the head.
- **Graphics**: Random women over 60 wore any haircut, afros and mohawks included: they now wear the hair of women their age.
- **Player**: Character creator: faces looked dark, brown and greyish there: they are now shown under the game's own light, with a natural skin colour.
- **Player**: Character creator: a face made from a photo now wears the parting its photo shows, where it mostly came out combed back; light eyes, dark blond hair and afro hair are read better on small or bright photos.
- **Graphics**: Long hair lay flat on the skull over a bare forehead: with a parting it now falls from it over the corners of the forehead, with volume on top.
- **Player**: Character creator: faces made from photos all looked alike: the face now follows the photo's features more closely, with the eyebrows' own colour and a vivid lipstick.
- **Interface**: Repair missions keep their Locate button on the DataPad after another mission in the same village is finished.
- **Graphics**: Hair no longer stretches in the wind or aboard a moving vehicle, where it could reach a metre long.

## [0.1.0-dev.202612110206] - 2026-12-11

### Added

- **Interface**: Optional telemetry (errors and performance) in the debug settings, switched off by default.

### Changed

- **Graphics**: The game runs on the Godot 4.8 engine (and .NET 10).
- **Vehicles**: The truck's windscreen and door windows are made of glass.

### Fixed

- **Economy**: A delivery keeps enough crates at its depot for its whole quantity, older crates included.
- **Economy**: A delivery that finds no crate left to load says that delivering what you carry and turning it in early pays the share done.
- **Vehicles**: A wheel put back on its axle no longer stays in your hands.
- **Vehicles**: A hatch torn off in a crash no longer lights the open door warning nor sounds its alarm.
- **Vehicles**: The headlight light turns red when a headlight is broken.
- **Vehicles**: Aiming a part into an open hatch offers to fit it, no longer to drop it.
- **Vehicles**: The truck carries 1 300 kg before it is overloaded, the load missions are sized on.
- **Economy**: Crates packed before the ore weight change are repacked on the shelves at today's weight.
- **Props**: A loose truck wheel has its tyre and rim again.
- **Mining**: Iron ore shows its texture again.
- **Graphics**: Mined rocks no longer raise an error after a cut, and keep their band of ground at their foot.
- **Economy**: The crates kept for a transport mission are no longer released when the services fail to answer, or when one of two partners leaves the mission.
- **Economy**: A player who joins a transport mission later can take the crates already kept for it.
- **Economy**: No extra crates are kept for a transport mission while its ore is being refined.
- **Server**: A game server no longer crashes when a player quits while the warehouse crates held for transport missions are being updated.
- **Economy**: The server no longer risks a crash, or a stop of the warehouses' stock check, when a crate or a warehouse leaves the game while the services answer.
- **Interface**: The list of places is no longer left empty for the whole session after one failed load.
- **Interface**: Sharing a mission no longer risks a crash when its card is closed before the answer comes.
- **Performance**: The server's memory no longer grows with every position it publishes when the world is sent to it by whole zones.
- **Social**: Playtime is no longer counted twice for a player who leaves, or who crosses to another server and comes back.
- **Interface**: The mouse cursor is back on the main menu after leaving a game when the menu's 3D scenery is off.
- **Economy**: A crate carried by a player who leaves the game is put down where they stood instead of disappearing.
- **Vehicles**: The seat of a player who leaves the game from a vehicle with its door shut is free again.
- **Performance**: Leaving a planet or quitting the game now waits for the terrain work still running instead of leaving it behind, which could freeze or crash on exit and keep memory.
- **Player**: Objects can no longer be picked up, doors opened or rocks drilled from out of reach.
- **Vehicles**: A seated player can no longer take a second seat and keep driving the first vehicle.
- **Vehicles**: A wheel torn off a vehicle falls to the ground again instead of vanishing.

## [0.1.0-dev.202612091658] - 2026-12-09

### Added

- **Economy**: ARES Infra offers missions to repair damaged crates, containers, lampposts and abandoned vehicles, and fines the player who damaged them.
- **Vehicles**: The repair wrench now mends damaged objects too, and says how many parts of a vehicle are still to repair.
- **Audio**: Every stroke of the repair wrench can be heard by the players nearby.
- **Vehicles**: Vehicles dent where they are hit, lose paint and crack their windows, harder blows for deeper dents.
- **Vehicles**: Hard crashes break things: doors jam, headlights die, wheels and parts are torn off, the engine smokes and a wreck no longer starts.
- **Vehicles**: A repair wrench mends a damaged vehicle part by part, and a loose wheel can be bolted back on its hub.
- **Props**: Crates, pallets and shipping containers dent and scrape when they are hit.
- **Weather**: Sand storms and dust walls slowly wear the paint off what they blow against.
- **Audio**: Blows sound like the metal that takes them, heard by every player around.
- **PlanetTech**: Ten rock models for the floor of Tarsis 3's canyons (fallen sandstone blocks, cobbles, sand drifts, dried mud), each with four levels of detail.
- **Graphics**: Up close, volcano lava now shows real textures: a cracked crust with glowing cracks while hot, a black ropy crust once cooled, and a folded molten skin that flows with the lava.

### Changed

- **Interface**: The main menu shows Tarsis 3 at the hour it really is in the game.
- **Performance**: Ground you have already flown over now comes back from the cache in a fraction of a second, villages, buildings and the far horizon included, instead of being rebuilt for tens of seconds.
- **Performance**: Arriving on a planet over ground already seen shows it about twice as fast.
- **Performance**: Arriving in a village is smoother: the moons no longer stall the game while they load, and the village's ground and the teleporter no longer freeze it for a moment.
- **PlanetTech**: Cooled lava now stays black on a volcano until its next eruption, and fades away just before it.
- **Performance**: Lava flows cost players' computers far less, and up to 6 flows can be shown at once instead of 2.

### Fixed

- **Props**: Containers, pallets and ration packs are painted again instead of plain white.
- **Graphics**: The game no longer crashes after walking into many homes of a village.
- **Graphics**: Cooling lava no longer disappears into grey square holes: it gathers dust and breaks up into patches.
- **Graphics**: Lava no longer shows straight streaks up close.
- **Graphics**: Lava on a volcano's flanks now lies on the ground: it no longer floats a metre above the dips with its edge in the air.
- **Audio**: The volcano's falling stones keep making a sound when they hit the ground, not only the first one.

## [0.1.0-dev.202612032221] - 2026-12-03

### Added

- **Graphics**: The settings show which graphics API the game runs on (Vulkan, Direct3D 12…), next to the FPS.

### Changed

- **Player**: A character's height now stays between 1.60 m and 1.90 m in the character creator.
- **Graphics**: The default field of view is now 75 (vertical), so the sides of the picture no longer stretch; a field of view you already chose is kept.

## [0.1.0-dev.202612022245] - 2026-12-02

### Added

- **Interface**: The loading screen says what it is loading, with figures, shows from the start of the game and has a turning ring and tips about the game's features.

### Changed

- **Performance**: The server can keep in memory only the objects near its players and let go of the rest, instead of everything it ever loaded (off until Horizon enables it).
- **Weather**: Dust walls and dust devils are now decided by the server: every player sees the same ones, and the village alarm hears the same walls.

### Fixed

- **Graphics**: The ARES logo on containers no longer sparkles with a white spot as you move around it.
- **Performance**: A player joining a server that receives only the objects near its players now spawns in their bed and can play.
- **Weather**: A dust wall passing behind a volcano's smoke is no longer drawn over it.
- **Performance**: The server gives its memory back after players disconnect, instead of staying at its highest level.
- **Performance**: The server's memory no longer grows with each wave of players: the ground collisions it reads from its cache are freed again.
- **Performance**: Game and server no longer keep in memory, for good, each resource they load in the background (engine fix).
- **Interface**: The loading screen now stays until the ground around you is drawn with its textures: no more black ground when stepping out of your container.
- **Interface**: You can no longer get up and walk away while the loading screen is still showing.
- **Weather**: Dust devils and dust walls take the light of the ground: no more ochre devil over white ground, nor bright walls at dawn or at night.
- **Weather**: The village storm alarm now sounds for the dust walls that come with the weather, not only for those called in.
- **Weather**: In a dust storm, the volcanoes' smoke, the dust walls, whirlwinds and lightning, and the characters' hair fade into the haze like the land behind them, instead of standing out crisp and bright.
- **Weather**: The volcanoes' smoke is lit by the storm's light, dimmed and brown, instead of a clear day's.

## [0.1.0-dev.202612011327] - 2026-12-01

### Added

- **Star map**: The system chart shows SandBox's journey since its orbit was set going on 13 June 2026: where it started, the stretch of orbit covered and the kilometres travelled, live.

### Changed

- **Mining**: Mined rocks and ore crates weigh five times more, while a rock still takes as many cuts before it can be carried.

### Fixed

- **Mining**: Rocks that fall from a mine face are solid angular blocks, without thin tongues sticking out.
- **Mining**: A rock cut in the mine keeps its pieces when the server restarts, instead of coming back whole.

## [0.1.0-dev.202611301938] - 2026-11-30

### Fixed

- **Performance**: The game no longer drops to 1-3 FPS in the village about a minute after arriving.
- **Props**: A carried battery or crate no longer fills the view of a short character, nor when it is turned upright.
- **Player**: Jumping while crouched now stands the character up instead of landing crouched.
- **Interface**: The debug panel can be shown and hidden while the DataPad or the star map is open.
- **Graphics**: The stones of the ground look raised again under a lamp instead of hollow.
- **Economy**: The columns of the town hall's materials market board line up from row to row.
- **Social**: The chat's tabs and channel menu list the same channels, and a channel that cannot be used yet says why.
- **Social**: A squad invitation names the invited player, shows as pending on its button and notifies the invited player.
- **Star map**: A finished mission's zone no longer stays on the charts, the vehicle's screen included.

## [0.1.0-dev.202611300519] - 2026-11-30

### Fixed

- **Weather**: The game no longer crashes when joining the server.

## [0.1.0-dev.202611300024] - 2026-11-30

### Changed

- **Buildings**: The screens of machines far away show their brand's colours, and light up as you come within 35 m.

### Fixed

- **Performance**: A village whose warehouses hold hundreds of crates, rocks and shelves stays smooth: what is far away is drawn in batches and comes back to life as you get close.
- **Performance**: The terrain of a village is built about three times faster.
- **Performance**: Arriving in a village is smoother: buildings, screens, shadows and wind dust cost less while it appears.
- **PlanetTech**: On arrival in a village, the ground under your home appears much sooner and you no longer fall through it.

## [0.1.0-dev.202611291459] - 2026-11-29

### Changed

- **PlanetTech**: Sandbox no longer shows the test kilometre markers left along a road.

## [0.1.0-dev.202611282333] - 2026-11-28

### Added

- **Controls**: Virtual reality: start the game with `--xr-mode on` to play with an OpenXR headset (SteamVR, Monado, Meta...), the controllers acting as a gamepad.
- **Controls**: In VR, walk where you look or where your hand points, step around the room, turn by steps or smoothly, recentre the view, or play seated: the comfort options are in Settings > General.
- **Interface**: In VR, the menus float in front of you and the interaction prompt hangs over what you aim at; a finger presses the screens.
- **Player**: In VR, your avatar's arms and fingers follow your hands, and the players near you see them.
- **Interface**: The main menu warns when the game could not start on Vulkan, explains what it changes, and gives a link to reinstall the graphics driver.

### Fixed

- **Graphics**: Fumarole plumes show on planets again.
- **Graphics**: When the game runs on Direct3D 12, the world no longer disappears in busy places (such as next to a truck), leaving only the sky and slowing the game down.
- **PlanetTech**: The ground no longer stays missing after a network hiccup: a piece of terrain that failed to download is now asked for again, instead of waiting until a return to the menu.

## [0.1.0-dev.202611281652] - 2026-11-28

### Added

- **Social**: The chat has tabs for each channel, in its colour, with a mark when a channel has unread messages.
- **Economy**: A mission can be handed in before it is finished, for its share of the pay less a penalty.
- **Weather**: Villages sound a siren when a dust wall or a storm is coming, and while it is there.
- **Weather**: Street lamps come on when a storm darkens the day.
- **Controls**: The spaceship has its own keys, in a Ship tab of the controls: changing one no longer changes the truck's, the walk's or the EVA's.
- **Vehicles**: The spaceship's rear ramp opens and closes, on foot by looking at it or from the pilot's seat, and a truck fits in its hold with the ramp closed.

### Changed

- **PlanetTech**: The game downloads the railway and bridge data of the region around the player instead of the whole planet's: about 1 MB instead of 8 MB before a planet can start.
- **Graphics**: A more natural picture: new tone mapping chosen by the team, and softer edges between the sun's shadow areas.
- **Weather**: A dust wall darkens the day gradually as it comes, stays dark through its dusty tail, and its roar grows before it arrives.
- **Economy**: Mission steps are shown in green once done, and a notification comes at each step rather than at each crate.
- **Performance**: Arriving on Tarsis 3 no longer freezes the game for several seconds while the planet is set up.
- **Performance**: Your character appears in the world without the long freeze it caused: the services tablet is built when first opened, and the sky's shaders are prepared while the menu shows.
- **Performance**: Arriving in a village no longer freezes the game for long moments: buildings, terrain pads, volcanoes and rocks come in without stopping it.
- **Performance**: The first spawn building and the first volcano you meet no longer freeze the game.
- **Performance**: Arriving in a village lays its rocks and stones in seconds instead of minutes.
- **Performance**: Driving across rocky ground runs faster: gravel and pebbles no longer cast shadows.
- **Performance**: The game uses about 500 MB less video memory in a village.
- **Performance**: Each character met takes less video memory for their hair.
- **Graphics**: The shine of the crushers' and refineries' metal now shows only within about 30 m of them.

### Fixed

- **Interface**: The bug report form opens again while typing in the chat.
- **Social**: The squad page no longer says you are already in a squad when you are not.
- **Star map**: Locating a mission now shows its place on the map, for every mission.
- **Economy**: The step to load the crates is only done once all of them are loaded.
- **Vehicles**: The truck brakes as soon as the brake is pressed.
- **Star map**: Canyons are no longer drawn over the mountains, the mountains show again and the map opens without freezing.
- **Weather**: Volcano smoke no longer shows through the dust sea.
- **Buildings**: The ground-coloured band at the foot of walls is lower and no longer shows inside homes.
- **PlanetTech**: On a slow connection the game no longer freezes for minutes at start-up nor rebuilds the ground around railways and bridges: their precomputed data now arrives in full.
- **PlanetTech**: Rocks no longer stop a vehicle where none is drawn: they appear in time, even when driving.
- **PlanetTech**: Rocks collide along their shape instead of an invisible box around them.
- **Graphics**: Aboard a spaceship that rolls or loops, the sky, the time of day and the light no longer change.
- **Star map**: At a spaceship's controls, the star map's view cone points where the ship faces, even when it rolls.
- **Vehicles**: The garage hands out the spaceship far enough from its terminal for the ramp to open.

## [0.1.0-dev.202611270932] - 2026-11-27

### Fixed

- **Interface**: The game no longer stays stuck on the loading screen at start on some PCs while the main menu's scenery loads.

## [0.1.0-dev.202611270727] - 2026-11-27

### Fixed

- **Performance**: Fewer freezes for everyone on a busy server: props lying still and warehouse crates no longer slow the server down.

## [0.1.0-dev.202611261345] - 2026-11-26

### Added

- **Vehicles**: Garages can hand out a spaceship: take the pilot's seat, fly it in every direction, set its speed with the limiter, the cruise control and the mouse wheel, and read its speed on the cockpit screen.
- **Vehicles**: You can walk up the spaceship's ramp and move around its cabin, even while it flies; leaving the pilot's seat keeps you inside.
- **Audio**: The spaceship's engine, thrusters and manoeuvring jets can be heard.
- **Weather**: Sandbox's dust sea is drawn: a white sea of billows seen from the plateaus, and inside it a pale overcast with about a kilometre of visibility; under its base, 500 m up, the basins see about ten kilometres in its dim light.
- **Weather**: Seen from above in the sun, the dust sea shows a glory of coloured rings around your shadow, and its thin edges near the sun shimmer with iridescent colours.
- **Audio**: Dust devils, dust walls and the sparks inside them can be heard: a far rumble growing as a wall nears, the blast of its front, the storm all round inside it.
- **Weather**: With the weather debug option on, the planet map shows the weather: isobars, wind arrows, highs and lows, and the weather under the cursor.
- **PlanetTech**: The large scattered rocks of a planet are now solid: players and vehicles bump into them instead of driving through.
- **PlanetTech**: A debug option shows the rocks that collide as cyan boxes, with how many stand around you.
- **PlanetTech**: The large scattered rocks of a planet are now solid: players and vehicles bump into them instead of driving through.
- **PlanetTech**: A debug option shows the rocks that collide as cyan boxes, with how many stand around you.
- **Interface**: A new setting turns off the shake and blur effects (earthquakes, shock waves) for players prone to motion sickness.
- **Weather**: A debug option shows the weather where you stand (wind in m/s and km/h, temperature, pressure, dust) and a compass with the wind's arrow.
- **PlanetTech**: Tarsis 3 has weather: winds by latitude, pressure systems and dust storms sent by the weather service, the same for every player.
- **Graphics**: Dust devils and dust walls on Tarsis 3, following the weather: walls fall from the cliffs in the evening and run with the wind.
- **PlanetTech**: Tarsis 3's corundum plateaus have their own ground per rock, with soft frontiers between zones, and rocks of every size scattered over them, away from roads, buildings and villages.
- **PlanetTech**: The terrain's levels of detail now ease into each other instead of popping, and the far terrain is finer.
- **Interface**: In the character creator, buttons at the bottom right of the figure make the face smile, laugh, wink, look surprised, sad, angry, disgusted or afraid.
- **Interface**: In the character creator, every line has a die to draw it again at random and a lock to keep it through random draws; a whole menu can be locked at once.
- **Interface**: In the character creator, a "Vary" button moves the open menu's sliders a little, and "Unlock all" frees every locked line.
- **Controls**: In the character creator, R or the pad's X draws the selected line at random, L or the pad's Y locks it.
- **Player**: Random characters now have faces modelled on real European, African and East Asian faces, by sex and age.
- **Interface**: In the character creator, face sliders stop before the face stops looking human, depending on the other sliders already moved.
- **Interface**: In the character creator, the "Thinness" body slider stops at 80 % of its travel.
- **Star map**: The streets and paths inside a village are drawn on the map.
- **Graphics**: Street lamps and room lights cast shadows, up to a distance you set in the graphics options.
- **Interface**: The main menu warns when the graphics driver is too old to run the game safely (NVIDIA), and gives a link to download the latest one.
- **Interface**: The bug report form shows your coordinates in the world and on the planet, and sends them with the report.
- **Interface**: A bug report can carry up to five captures: "Attach another capture" lets you go and show something else, then press the bug report key again.
- **Interface**: "Continue later" keeps the bug report you were typing; the bug report key brings it back.
- **Interface**: A bug report can be added to a bug already reported, found by a few words in the form.

### Changed

- **Weather**: Dust walls take the colour of the ground they run over and hide the sun behind them; their wind rises in a gust after a short lull instead of all at once, and stops at their top.
- **Weather**: Dust devils are rare under the dust sea, where little sunlight warms the ground.
- **Weather**: Over the dust sea the sky stays light away from the sun, lit from below by the white sea; under it the sun's disc no longer shows through.
- **Audio**: The wind of the ground fades as you fly high above it.
- **Vehicles**: The weather's wind now slams an open vehicle door: a head wind shuts it sooner, a tail wind later, and a strong gust can slam a door left open on a parked vehicle.
- **Weather**: Tarsis 3's winds are a little weaker and its poles milder: the climate follows the planet's corrected albedo.
- **Graphics**: An erupting volcano now lights its flanks and the ground around it in orange, glows at its vent, sends incandescent flows down its slopes and throws brighter lava bombs.
- **Graphics**: By moonlight, a volcano's plume now catches the light of the moons like the landscape, and its edge stays smooth from far away.
- **Audio**: Strong eruptions now shake the ground with short earthquakes felt up to about twenty kilometres, and the shock wave of each explosion jolts the view as its sound arrives.
- **Audio**: A far explosion now sounds like the dull thump of its shock wave, deeper and fainter with distance, and an earthquake rumbles under your feet.
- **Audio**: Lava bombs and stones are now heard crashing, bouncing and rolling around you, and ash and lapilli patter down when you stand under an erupting plume.
- **Graphics**: Under an erupting plume, ash and lapilli are now seen falling around you, carried by the wind.
- **Graphics**: Every volcanic explosion now lights up the vent, the whole lower plume and the slopes for kilometres in a white flash turning to a red glow, seen before its sound arrives.
- **Graphics**: The shock wave of a nearby explosion now jolts the view and ripples across the screen as it arrives.
- **Interface**: In the bug report, a bug already fixed for the next build shows with a blue square.
- **Performance**: Joining the game freezes far less long when the planet and your character appear.
- **Performance**: Better framerate and much less CPU use in the mining village; the rocks around it appear sooner.
- **Graphics**: The whole corundum plateau of Tarsis 3 has the cracked rock ground laid in hex tiles, its stones and cracks visible in full sun too.
- **Performance**: Terrain near biome zone edges is built faster, on the clients and on the server.
- **Interface**: In the character creator, random draws keep the character's sex and origin unless they draw them, and draw the face's detail sliders instead of resetting them.
- **Player**: Random faces are more natural: no more pouting lips or doll's eyes.
- **Star map**: Roads, paths, highways and railways are drawn wider and darker on the map, and the canyons follow their bends smoothly.
- **Star map**: The slopes that lead down into a canyon show on the map, paler as the canyon gets shallower.
- **Graphics**: The game runs on Godot 4.7.2.
- **Interface**: When your character cannot appear in the world, the error message now says what is really missing, or that the computer cannot keep up.

### Fixed

- **Interface**: The DataPad, the star map and the other panels work again at a spaceship's controls, and the vehicle keys no longer act under the controls help or the bug report.
- **PlanetTech**: A road redrawn on a planet appears in full, instead of stopping at the edge of ground built before it.
- **PlanetTech**: Scattered rocks take the colour of the ground they stand on instead of a pale beige.
- **Server**: NPCs that cannot reach their destination walk as close to it as they can instead of standing still.
- **Graphics**: At night, a volcano's plume no longer shows as a grey cloud lit by a sun that has set: its top is dark and only the lava lights it from below.
- **Weather**: The band of wind-blown dust on the horizon no longer swells and shrinks on its own, and no longer glows at night.
- **Performance**: Towns no longer pay an extra few milliseconds every four seconds to keep the lamps' shadows in place.
- **Performance**: The game no longer stays frozen when quitting after visiting a village.
- **Graphics**: The ground of a planet keeps its look on the parts built while you were still far from it.
- **Graphics**: The ground around the mining village's mine no longer shows patches of a plain old texture.
- **Player**: Hair parted on one side no longer draws thin lines across the cheeks.
- **Player**: A face seen close up no longer goes still for a moment when its look changes, and keeps its expression while a creator slider is moved.
- **Player**: African faces have a narrower mouth and thinner lips, closer to real faces.
- **Player**: East Asian faces have wider, more open eyes, closer to real faces.
- **Player**: Random faces are slightly less wide and their nose better shaped, closer to real faces.
- **Player**: The back no longer looks broken at the lower back and under the neck on round or thin bodies.
- **Player**: European faces have a fuller mouth and a less pinched nose.
- **Interface**: The bug report form has its mouse cursor when opened from a bed.
- **Interface**: The focused button of a service screen shows a visible ring.
- **Player**: Lying down, the torch points where you look.
- **Buildings**: Teleporting to a village lands you in front of its teleporter cabin instead of inside the depot.
- **Buildings**: The ration dispenser wears the colours of ARES Living.
- **Buildings**: A dispenser's countdown starts at the right second, whatever the time your computer is set to.
- **PlanetTech**: The black band across the top of the slopes that lead down into a canyon is gone.
- **Buildings**: Vehicle lifts load again in the released game: their landings failed to load.
- **Graphics**: Lamps, floodlights and headlights cast the shadows of what moves under them again, as soon as it moves.
- **Server**: A slow computer no longer gets "the parent object never arrived from the server" while the world is still loading.

## [0.1.0-dev.202611200651] - 2026-11-20

### Added

- **Interface**: A bug can be reported without leaving the game: F9 takes a capture and opens a form (title, severity, description, steps, actual and expected result), sent to the QA team with your build, your machine's configuration and the end of the game's log. It works in the menus too, and a line at the bottom right of the screen recalls the key.
- **Audio**: The truck has a new horn and the lift platforms a new running sound.
- **Audio**: The buttons of a lift's screen make a sound when pressed, heard by the players around.
- **Audio**: Volcanoes are now heard: steam near the crater, a rumble and cracking rock that rise before an eruption, then blasts for as long as it lasts.
- **Audio**: A distant volcano is heard late, by the time its sound takes to travel, and more muffled the farther away it is.
- **PlanetTech**: The ground shakes under your feet near an erupting volcano.

### Changed

- **Performance**: The main menu appears a few seconds sooner at startup.
- **Economy**: A full ARES warehouse no longer takes what you bring outside a mission: its stock screen shows what it buys no more, its shelves and its storekeeper refuse the crate, and you keep it.
- **PlanetTech**: The terrain features (biomes, roads, mountains, volcanoes) are streamed from the tile service instead of shipping a 1.4 GB file with the game.
- **Buildings**: Improved road layout in factory and mining towns: new roads, better curves, improved position of various visual elements.

### Fixed

- **Performance**: The game's shaders now ship ready-made: the first launch and the first launch after an update no longer freeze several seconds at a time while they compile.
- **Vehicles**: A short press on the horn now honks; it only sounded while the key was held.
- **Vehicles**: Teleporting while seated in a truck no longer freezes you: you travel with the truck and arrive in your seat.
- **Buildings**: Street lamps no longer stay lit in daylight after you come back to a village.
- **Star map**: The chart's right-click menu no longer stays on screen when you leave its tab, and the DataPad's tabs answer after a right click on the chart.
- **Performance**: The game's preparation at the menu now finishes: in released builds it stopped partway, so places, vehicles and items were never ready ahead and froze the game when first met.
- **Performance**: On a first launch or after an update, the game no longer freezes for several seconds at the menu while it gets ready.
- **Graphics**: On weak PCs, the game no longer freezes at the menu until Windows closes it: the live menu background is off by default there.
- **Graphics**: Entry-level GeForce GT cards now start on the Low graphics preset.
- **Interface**: The mission terminal offers again a mission you abandoned or let expire, instead of saying you already have it.
- **Mining**: Rock pieces no longer fall through the ground when you cut a rock or break a mine face: one that goes through is put back on the ground, or on the floor of the mine.
- **Graphics**: The game no longer crashes while preparing the game at the menu when a village or city cannot be read.
- **Graphics**: The shadows cast by lamps (apartments, depot, floodlights, headlights) no longer vanish and come back every few seconds.

## [0.1.0-dev.202611171930] - 2026-11-17

### Changed

- **Player**: A character can no longer be left without clothes: the torso and legs are always dressed.
- **PlanetTech**: Volcanic rocks throw up dust and clods of earth, in the colour of the ground they hit, each time they land or bounce.

### Fixed

- **PlanetTech**: Caves with a wide, low entrance no longer hide their gallery behind a wall: the floor runs straight in.
- **Player**: An error at spawn no longer stops your own character from being set up.

## [0.1.0-dev.202611171246] - 2026-11-17

### Added

- **Interface**: The debug panel shows your ping to the server, refreshed every second.
- **Player**: Characters wear several garments at once, chosen zone by zone and layer by layer in the character creator.
- **Player**: A garment chosen in the creator takes off the ones it cannot be worn with.
- **Social**: Players can now speak to the people around them on the new "Say (nearby)" channel: the line appears above their head, like an NPC's.

### Changed

- **Player**: Shoes are chosen apart from the clothes, and existing characters keep the outfit they wore.
- **Social**: A message that is too long, too fast or sent while too many lines are waiting is now refused with an explanation in the chat, instead of being cut or silently dropped.

### Fixed

- **Social**: A notification with no title shows its message again.
- **PlanetTech**: Roads seen from afar are no longer missing in places.
- **Performance**: The game no longer freezes and closes ("not responding") on Windows while the main menu loads.
- **Performance**: The main menu no longer freezes for several seconds the first time it is shown after an update.

### Security

- **Player**: The game log no longer shows the player's login token, so a log shared to report a bug is safe to post.

## [0.1.0-dev.202611161605] - 2026-11-16

### Added

- **Player**: A character creator, from the main menu and when entering the game for the first time: body, face, skin, eyes, hair, beard and outfit.
- **Player**: Your character can be made from photos of your face, or from your webcam on Linux.
- **Player**: Other players see your character as you made it, and it is kept for your next session.
- **Player**: Every non-player character has a face and a body of their own.
- **Graphics**: Hair, eyebrows and beards are made of hairs, and hair moves with the wind and with your movements.
- **Graphics**: Faces blink, look around and move when talking.

### Changed

- **Graphics**: Skin, eyes and lips look real: freckles, moles, wrinkles that come with age, a coloured iris.

### Fixed

- **Graphics**: Roads are no longer black with a glint that changes as you turn.
- **Star map**: A maintenance icon no longer stays in the middle of the star chart near a mine.
- **Buildings**: You can no longer walk through the handrails of the housing stairs.
- **Graphics**: Distant mountains no longer turn black when you look up after riding a vehicle.

## [0.1.0-dev.202611141220] - 2026-11-14

### Added

- **Buildings**: The garage has three vehicle terminals, each with its own bay.
- **Economy**: A mission's sheet has a button that shows its place on the star chart, at the kiosk and on the DataPad.

### Changed

- **Star map**: Mine lifts and canyon lifts have their own name and colour on the star chart.
- **Star map**: A group of places on the star chart shows the name of the one you are standing in.
- **Star map**: A broken machine has its marker on the star chart.
- **Economy**: A repair mission says which lift is broken and which part of it.

### Fixed

- **Star map**: A lift icon no longer stays in the middle of the star chart near a mine.
- **Star map**: The icon of a group of places no longer has a smear on its top.
- **Audio**: Footsteps on a mine's lift play their sound.
- **Interface**: The players around see a repair made on a wall screen.
- **Interface**: A mission kiosk no longer keeps another player's missions after you watched them use it.
- **Star map**: A village is one marker on the star chart, not a group with its own depot.
- **Star map**: Showing a mission's place on the star chart no longer says the place is not on the chart.
- **Star map**: Going to a place on the star chart no longer zooms out when you are already closer.
- **Economy**: A repaired machine works again when the mission service is slow to answer.
- **Interface**: A corporation's treasury shows without pressing Load.
- **Interface**: The market board says "No trading" for a resource nobody holds or asks for.
- **Interface**: Jumping in front of a screen no longer presses its last clicked button again.
- **Player**: Crouching after lying prone no longer puts the view on the ground.
- **Buildings**: The housing stairs have posts under their handrails, and their steps no longer stick out.
- **Star map**: The star chart no longer shows canyons that do not exist on the ground.
- **Interface**: The DataPad no longer shakes when read from a vehicle.
- **Graphics**: Asphalt roads are lit the same whichever way you drive, and the corundum highway no longer looks wet.

## [0.1.0-dev.202611121027] - 2026-11-12

### Added

- **Buildings**: Machines break down: the screen shows a breakdown, the machine sparks, and ARES Machinery offers a mission to repair it.
- **Buildings**: A broken machine is repaired on its own screen by bringing three linked gauges into line, in view of the players around, then restarts for 30 seconds.
- **Buildings**: The changing rooms of the mines are open, and the mining tool dispensers now stand inside.
- **Audio**: A mission ready to hand in, a paid mission or a sale in a warehouse plays a single chime instead of the repeated beep.
- **Audio**: The screens of the machines and of the buildings hum softly when stood close to.
- **Audio**: Caves and mines have their own air, and the wind and the storms are no longer heard down there.
- **Player**: Holding the click on a screen keeps the arm out, the finger following the crosshair.

### Changed

- **Mining**: A crate of crushed ore counts for the metal it holds: purer ore pays more, and refining gives as many kilograms of ingots as went in.
- **Economy**: The market board tells a shortage from a saturated market, by a colour and a word, apart from the price's trend over a day.
- **Interface**: The message shown without a mining tool names the changing rooms.
- **Mining**: The mine face breaks wherever the jackhammer hits it; the crack only shows the layer about to fall.
- **Mining**: After breaking a layer, the player steps back a few metres, out of the way of the falling blocks.

### Fixed

- **Mining**: Mine dust drifts down the gallery in a ragged cloud instead of a round bubble.
- **Mining**: Dust now hides other players like it hides the rock.
- **Mining**: A rock small enough to carry no longer shows a crack line.
- **Props**: "Carry" shows from any side of a rock or a crate.
- **Mining**: No more step in the floor between the lift and the galleries.
- **Vehicles**: The mine's truck elevator ramp no longer shakes the platform, and the deck stands level with every floor.
- **Vehicles**: A truck no longer hops on the mine's lift, nor flashes elsewhere when driving on or off it.

## [0.1.0-dev.202611111658] - 2026-11-11

### Added

- **Mining**: Mining villages have a mine: a deep shaft with several levels and galleries, straight or winding, to explore by truck.
- **Mining**: Drill a gallery's face for 20 seconds: it cracks open and its blocks fall, rocks carrying gold to cut until you can carry them.
- **Mining**: A falling layer fills the gallery with dust that clears after 40 seconds.
- **Vehicles**: A truck elevator takes trucks down the mine's shaft, stopping at each level; a level's kiosk calls it there, and its ramp folds up while it moves.
- **Economy**: A market board at the town hall shows each material's price, its change over a day and its curve.
- **Interface**: The warehouse boards show pictograms, shelves and weights, page by page.
- **Audio**: Two more music tracks play in the villages.
- **Economy**: Ore shelved in a warehouse outside any mission is bought at the market price, with a notification.
- **Economy**: ARES Security offers inspections: drive to a zone shown on the star chart, 5 to 40 km from a village, and get paid on arrival.
- **PlanetTech**: Caves dug in corundum have milky white walls and grow crystals in the colour of their rock, rubies in white corundum.
- **Player**: The torch has a UV mode (Alt+U) that makes crystals and milky stone glow.
- **Graphics**: Crystals catch the torch light like real gems: bright glints and sparkles of their colour that move as you walk around them.

### Changed

- **Graphics**: Daylight no longer reaches down a mine: only your torch lights it.
- **Vehicles**: Crates and rock pieces set down in a truck bed line up on a grid; what finds no room settles by itself, piles included, and stays put on the road.
- **Interface**: A transport mission lists its steps, loading, refining and delivery, and ticks them as they are done.
- **Player**: Objects are reached from 2 m instead of 1.5 m.
- **Mining**: The mining tool is on the belt when logging in.
- **Graphics**: Daylight no longer reaches inside caves: only your torch and the glowing crystals light them.

### Fixed

- **Vehicles**: Trucks driving into caves and mines are no longer thrown back to the surface.
- **Performance**: No more long freeze the first time you look down a mine.
- **Interface**: A finished or abandoned mission no longer stays open in the DataPad.
- **Economy**: Bank transactions show the mission they pay, a readable type and their date.
- **Props**: A mission crate keeps its mission band through the refinery, and its plate shows sooner.
- **Mining**: The Carry prompt shows on the rock piece looked at, its line starts from that piece, and that piece is the one taken.
- **Mining**: The mining tool no longer turns round while cutting.
- **Interface**: The prompt to put the tool down no longer points at a nearby object.
- **Interface**: A mission's issuer reads by its name and what it is, ARES · Corporation, instead of "politics".
- **Vehicles**: A rock piece set down in a truck bed rests on the floor instead of floating.

## [0.1.0-dev.202611092135] - 2026-11-09

### Added

- **Economy**: A crate kept or carried for a mission says so on its plate, with the mission's name.
- **Economy**: A mission shows its time limit before it is taken, and the time left once it is.
- **Interface**: F4 opens the DataPad straight on your missions; the key can be changed in the controls.

### Changed

- **Performance**: Lava flows now send a few kilobytes to nearby players instead of hundreds, and show at once for a player arriving mid-eruption.
- **Economy**: The crates in a warehouse have different weights.
- **Interface**: The DataPad's mission lists open their first mission when you change tabs.
- **Buildings**: The mining village has four crushers.
- **Buildings**: The factory city's street lamps face the road.

### Fixed

- **PlanetTech**: Lava now flows down erupting volcanoes for every player nearby.
- **Performance**: Lava flows and volcano smoke no longer lower the frame rate near an erupting volcano.
- **Server**: A server no longer disconnects in a loop when a lava flow is under way in its zone.
- **Economy**: Taking a crate for a mission no longer has another one kept for you on a different shelf.
- **Economy**: A mission crate put back on a shelf stays the mission's.
- **Economy**: The pickup screen names the buffer rack.
- **Interface**: Raising the DataPad puts down what you carry, and no prompt shows over it.

## [0.1.0-dev.202611082200] - 2026-11-08

### Added

- **Economy**: The crates on a warehouse's shelves are its stock: they disappear as the village consumes and appear when it receives goods.
- **Economy**: A crate shelved in a warehouse belongs to the warehouse's owner, and the crates a transport needs are kept for its players.
- **Economy**: Warehouse shelves are numbered and their aisles painted on the floor.
- **Economy**: A screen in the warehouse lists what it holds, and another the crates waiting for each transporter.
- **Vehicles**: A truck's plate names the player who had it delivered.
- **Audio**: Voice is push to talk by default, and the microphone can stay open in the settings.
- **Player**: You see your own tool on your belt.

### Changed

- **Interface**: The DataPad has a new look: a dark interface with amber accents, each app's title and sections in its header, and tabs underlined below.
- **Interface**: The DataPad's home shows your balance, shortcuts to your missions, friend requests and inventory, and your missions in progress with their current step.
- **Interface**: The DataPad's screens show their lists beside the selected item's details or beside their form.
- **Interface**: Reports and diagnostics are grouped in the More app of the DataPad.
- **Interface**: An empty list on the DataPad says what will show there, with a button when there is something to do about it.
- **Economy**: Your mission cards show the route, the current step and its progress, and a mission is shared from a Share button in its details.
- **Economy**: A stack of your inventory can be put on sale straight from its details.
- **Economy**: A transfer shows a summary of the amount and the balance left before you send it.
- **Mining**: The refinery takes several crates of one owner and shows its metal in kilograms.
- **Vehicles**: An overloaded truck drains its battery three times faster.
- **Buildings**: A teleporter in use shows the others what its user is choosing.
- **Buildings**: The town hall's gold trim stays lit by day.

### Fixed

- **Star map**: The star chart opens again on the DataPad's Navigation tab after the game language changes.
- **Mining**: The refinery says why it refuses crates of different owners.
- **Economy**: A mission's place reads by its name instead of a code.
- **Economy**: A kiosk's In progress tab no longer shows the missions that ended.
- **Star map**: A mission's markers leave the chart when the mission ends.
- **Social**: A notification names the player it is from.
- **Interface**: Inventory goods read as their name and weight.
- **Interface**: A dispenser shows a delivery ordered by a character instead of its screen saver.
- **Vehicles**: The chart on the truck's cab screen no longer shows key help.

## [0.1.0-dev.202611071908] - 2026-11-07

### Added

- **Mining**: The refinery gathers several crates of crushed ore until it holds a full crate of ingots, which you can also extract earlier.
- **Interface**: A screen in use by a player shows the others what they are doing, without letting them touch it.
- **Economy**: Your missions are sorted into In progress, Done and Stopped tabs, and an objective names the place it happens.
- **Props**: A hauling crate shows its plate on its top too, and shelved crates show it to the aisle.
- **Props**: A load let go in the air shows a line and a cross where it will land.

### Changed

- **Mining**: Crushing and refining take 5 seconds, and a full crusher waits for its crate to be extracted.
- **Economy**: Mission quantities are in the unit of the goods: kilograms and tonnes, litres and cubic metres.
- **Economy**: Your mission's progress updates on the DataPad as you deliver.
- **Vehicles**: A truck's battery drains with the load it carries and the slopes it climbs.
- **Vehicles**: The truck's middle screen shows the rear camera before the chart.
- **Buildings**: The town hall's giant screen is a third shorter.
- **Interface**: The DataPad apps no longer have a Home button, and their title sits above their tabs.

### Fixed

- **Vehicles**: Only objects a player can carry load into a truck bed.
- **Player**: Lying in bed no longer spins the head.
- **Player**: The Drop prompt no longer stays on after reconnecting.
- **Interface**: The DataPad's notification light keeps blinking until you open the news.
- **Performance**: Screens out of sight no longer cost frame time.
- **Server**: Walking or driving into a new area no longer makes everyone's movement stutter for a moment.
- **Mining**: A mining field filling with rocks no longer freezes the server.
- **Performance**: Arriving near a village no longer freezes the game while its ground is laid.

## [0.1.0-dev.202611070913] - 2026-11-07

### Changed

- **Performance**: Villages and cities run much faster: machine screens no longer animate when nobody is looking at them.

## [0.1.0-dev.202611061946] - 2026-11-06

### Added

- **Mining**: Mining villages have a Crusher that turns the rock pieces you cut into crates of crushed ore, and factory cities a Refinery that turns a crate of crushed ore into ingots.
- **Props**: Hauling crates show on an e-ink plate what they hold, its weight, its purity and their owner, lit at night.
- **Economy**: Crates shelved in a cargo depot fill its warehouse, and delivery missions count what you bring there.
- **Economy**: Missions are turned in at the town hall of the village you deliver to, which shows their progress in a new In progress tab.
- **Economy**: A mission you took can be shared with your group or a player: progress and reward are shared.
- **Interface**: The DataPad tab a notification is about blinks until you open it, and mission categories have pictograms.
- **Buildings**: The town hall is now a modelled ARES building: a brutalist hall with its portal, control tower, plaza and stele, built for the polar cold.
- **Buildings**: Inside the town hall, a supervisor's office overlooks the hall, above the archives, with a guard post by the door.
- **Buildings**: The town hall shows every mission on offer on a giant board of classified ads that rolls without end, a new mission lighting up as it arrives.
- **Buildings**: Four mission kiosks in the town hall list the missions by type and by giver, sort them, show each one's details and let you accept it.
- **Interface**: A mission accepted at a kiosk lights up your DataPad, which opens on it.
- **Props**: Dispensers and kiosks wait behind a screen saver in their brand's colours, unlocked with a soft chime.

### Changed

- **Interface**: The DataPad shows the missions you took; missions are now taken at a town hall.
- **Buildings**: The mission kiosks stand beside the giant mission board.
- **Performance**: Arriving at a city is much smoother: buildings, shelves and signs no longer drag the frame rate down.
- **Performance**: Small parts of buildings are no longer drawn from far away, which raises the frame rate in cities.
- **Performance**: Driving no longer causes bursts of slow frames.

### Fixed

- **Audio**: Footsteps on the floor of a modelled building play the right sound everywhere.
- **Controls**: The mouse wheel scrolls the screen you are looking at instead of changing your walking speed.
- **Props**: The logos on the sides of the vehicle terminal are no longer stretched.
- **Server**: Arriving at a city no longer freezes the server for several seconds.
- **PlanetTech**: Players no longer fall through a city's ground while its collision is being built.
- **Buildings**: Village and city fences now stop players and vehicles.

## [0.1.0-dev.202611042208] - 2026-11-04

### Added

- **Buildings**: The mining villages are laid out after the village MVP: the mine, an avenue, pedestrian alleys, some thirty buildings named in neon.
- **Buildings**: The factory cities are laid out after the village MVP: a civic centre, housing, a fenced factory with its ore yards, furnaces and loading bays, logistics, a fenced Dedurium refinery and a wind field.
- **Buildings**: Sixteen new map icons: school, cemetery, prison, courthouse, place of worship, stadium, cinema, bank, police, fire station, checkpoint, bar, motel, driving school, administration, parking.
- **PlanetTech**: A village stands on one gentle common ground, with its roads, alleys and fences drawn on it.

### Changed

- **PlanetTech**: Tarsis III's road and rail network has been updated and its volcanoes revised.
- **Interface**: Prompts show the mouse button to press as a picture of the mouse instead of its name.
- **Graphics**: Neon signs wear the colour of the ARES subsidiary that runs the building, and never run past their wall, in any language.
- **PlanetTech**: The slope around a levelled building is a smooth S curve.
- **PlanetTech**: Terrain near the player appears faster: generating a piece of ground takes about 30 % less time.
- **PlanetTech**: Terrain around the player appears much faster: generating a piece of ground takes about a quarter of the time it used to.

### Fixed

- **Graphics**: The bulb of the 3.4 m street lamp lights with its photocell.
- **Audio**: Footsteps on placeholder buildings sound like rock instead of an error.
- **Graphics**: Every player sees the wind turbines at the same angle.
- **Player**: Leaving your home no longer sometimes sends you into space.
- **PlanetTech**: Caves are no longer placed with another cave's position when a player moves away while one is being fitted to the terrain.

## [0.1.0-dev.202611032229] - 2026-11-03

### Fixed

- **PlanetTech**: The game no longer crashes, in rare cases, while driving near caves, villages, bridges or railways, or with the star map open.
- **Player**: Walking no longer jerks back a little every few steps when the connection is uneven.

## [0.1.0-dev.202611030700] - 2026-11-03

### Added

- **Interface**: When the connection fails or drops, the game says why: server unreachable or network blocking UDP, connection lost, or game update needed.

### Changed

- **Server**: The game talks to the server over a faster, lighter connection: positions take a fraction of the bandwidth, and a lost packet no longer holds back the ones after it.

## [0.1.0-dev.202610312141] - 2026-10-31

### Fixed

- **PlanetTech**: The first player to enter a cave is now asked to name it, and the cave's banner shows who discovered it.

## [0.1.0-dev.202610312001] - 2026-10-31

### Added

- **PlanetTech**: The first player to enter a cave becomes its discoverer and can propose a name for it, which ARES reviews before it is published.
- **Interface**: A cave you discovered appears on your star map, and a banner names a cave when you enter it.

### Changed

- **Performance**: Caves are built several times faster as you approach them.
- **Performance**: When a cave cannot be placed on the relief, the caves waiting behind it no longer wait several minutes before they appear.

### Fixed

- **PlanetTech**: The ground meets cave entrances again: no more kerb round the opening on flat ground.
- **PlanetTech**: Cave entrance walls no longer stick out of the ground on mountain slopes.

## [0.1.0-dev.202610302025] - 2026-10-30

### Added

- **PlanetTech**: 200 explorable caves on Tarsis III, with sloping entrances, sinkholes and natural light shafts.
- **PlanetTech**: Varied rock formations around cave entrances and along sinkhole walls.

## [0.1.0-dev.202610272312] - 2026-10-27

### Added

- **Buildings**: The teleporters of the villages and cities are back in service.

### Changed

- **PlanetTech**: Tarsis 3's roads, biomes and mountains are updated, with two new mining villages.

## [0.1.0-dev.202610261740] - 2026-10-26

### Changed

- **Graphics**: The stars are sharp points instead of blurred blobs, and only a handful of them shine bright.

### Removed

- **Buildings**: The teleporters of the villages and cities are out of service for now.

### Fixed

- **Vehicles**: NPCs take a truck at the garage terminal again to drive to their factory.

## [0.1.0-dev.202610252104] - 2026-10-25

### Changed

- **Buildings**: A home's container now has a single door, always shut, beside an open doorway.
- **Interface**: The server debug readout shows the server border up to 30 km away and no longer lists every zone.

### Fixed

- **Buildings**: NPCs get out of their homes and walk the walkways without being stopped by the container doors.
- **Buildings**: The container door and walls no longer show a smeared texture.
- **Interface**: The chat no longer shows a scrollbar when it is full of messages; it only shows while writing.
- **Interface**: Past 100 messages, the chat keeps the last 50 with their own time, instead of keeping just one.
- **Server**: Players no longer move in jerks when an NPC nearby cannot reach where it is going.

## [0.1.0-dev.202610251555] - 2026-10-25

### Fixed

- **Player**: The first-person view no longer sees through walls when walking up to them, standing, crouching or lying against them.
- **Props**: A carried crate or rock can no longer be put down flat against a wall: aimed at one, it goes to the floor at its foot.
- **Vehicles**: Crates and rocks loaded into the truck bed no longer sink into its floor.
- **Vehicles**: A load put in the truck bed now stays between its sides instead of poking out or into the cab.
- **Interface**: On Linux, the game no longer closes at startup on systems without ICU (NixOS, minimal distributions).
- **Audio**: On Linux, the game no longer closes on entering the world when libva is missing: voice chat stays off instead.
- **Player**: NPCs no longer stay stuck at the cargo depot's door when they go to work.
- **Audio**: The game no longer crashes when it is closed on Windows.

## [0.1.0-dev.202610251000] - 2026-10-25

### Changed

- **Buildings**: The shower and toilet cabins are removed from homes for now.

### Fixed

- **Buildings**: The game no longer crashes when walking through a village of homes.

## [0.1.0-dev.202610250910] - 2026-10-25

### Security

- **Server**: A player can no longer take control of the commands reserved for non-player characters.

## [0.1.0-dev.202610232347] - 2026-10-23

### Changed

- **Props**: Admins can open the spawn wheel in every version of the game, to spawn objects and stock the cargo depots.

### Fixed

- **Interface**: The debug panel shows the number of servers and players of the universe as whole numbers.
- **Player**: Rocks and trucks keep their weight: a player no longer slides a rock around, and climbing onto a truck no longer flips it over or sends it spinning.
- **PlanetTech**: No more invisible wall in the canyons under the highway bridges.

## [0.1.0-dev.202610231800] - 2026-10-23

### Added

- **Props**: Admins can stock the shelves of the nearest cargo depot with hauling boxes from the spawn wheel.
- **Buildings**: Homes have a ceiling light, switched on and off from the door or from the bed.
- **Buildings**: A dim night light by the bed keeps a home from being pitch black.
- **Player**: You wake up lying in your bed when you connect.
- **Vehicles**: The garage has a touch-screen vehicle terminal: pick a vehicle on its screen and it comes out on the parking bay at once.
- **Props**: Each garage has a cargo pallet transporter, which can be pushed around.
- **Interface**: The action on an object shows in a frame beside the crosshair, a line drawn to it from the object; it can be turned off in Settings › General.
- **Vehicles**: Each component hatch of the truck bears its number, shown beside its box on the dashboard.

### Changed

- **Buildings**: The bedside lamp no longer comes on by itself at night: it is switched by hand.
- **Player**: Lying in bed, you can use the lamp or the light switch within reach; aimed at nothing, the action key gets you up.
- **Vehicles**: The truck's flatbed and rear plate are repainted.
- **Audio**: The electric truck has new sounds: a softer power sound when switching on and off, and a running hum that rises smoothly as it starts.
- **Buildings**: Anyone can close a home's front door left open, so it no longer bars a walkway; only its occupant can open it.

### Removed

- **Vehicles**: The garage's truck kiosk, replaced by the vehicle terminal.

### Fixed

- **Props**: Crates stored on a shelf no longer fall through it when the area changes server.
- **Performance**: A cargo depot full of crates no longer slows the game down to a few frames per second.
- **Interface**: When your session has expired, the connection error says to relaunch the game from the launcher.
- **Graphics**: Sunlight no longer shines through roofs: a shut home stays dark in daytime.
- **Buildings**: The metal doors inside homes no longer reflect the sky and the sun.
- **Buildings**: A village's housing blocks stand three levels high at most: a ground floor and two storeys.
- **Buildings**: A home's red or green ID plate keeps its colour when seen from afar.
- **Mining**: The mining tool shows its new model in hand, as it does on the ground.
- **Audio**: The game no longer crashes when quitting after a voice chat.
- **Star map**: The game no longer crashes now and then with the star map open.
- **Player**: Reading the DataPad no longer shows your own arm in front of its screen.
- **Buildings**: The open doors of the NPCs' homes no longer block the way like an invisible wall.
- **Buildings**: A door found open offers to close it, no longer to open it.
- **Interface**: The garage's truck kiosk, the signs of the garage and the cargo depot, the rock depot's screen and the vehicle lift's screen are translated.
- **Vehicles**: A seat behind a shut door no longer asks to open the door first: its handle offers it.
- **Controls**: The F1 help shows the keys to steer a vehicle.
- **Vehicles**: The truck's headlight glass lights up only when its headlights are on.

## [0.1.0-dev.202610221715] - 2026-10-22

### Fixed

- **Performance**: Characters no longer jump forward every ten seconds on servers that log their performance.

## [0.1.0-dev.202610221135] - 2026-10-22

### Added

- **Props**: Added materials and decals to the Hammerdrill

### Changed

- **Performance**: The shower and toilet cabins weigh far less on the servers.
- **Performance**: The roofs of the habitat containers cost far less to draw, with the same shape.
- **Buildings**: The paint's texture now shows on the roofs of the habitat containers.
- **Performance**: The game runs faster in villages, by day and by night, especially seen from above.
- **Performance**: The ground, the haze and the night lights cost less to draw, with the same look.

### Fixed

- **Performance**: Servers no longer slow down when players are in villages: the planet's gravity only checks what can move.
- **Props**: The toilet and the shower head can no longer be walked through.
- **Performance**: Arriving in a village no longer freezes the game while it is built.
- **Performance**: The main menu no longer stutters every second.
- **Performance**: The ground no longer stutters as it loads, along the railway as elsewhere.

## [0.1.0-dev.202610220605] - 2026-10-22

### Added

- **Player**: A movement log (client.ini) records how often and how regularly your own position reaches you, to report stutters.
- **Interface**: The debug panel shows how far the current server's border is in the direction the camera looks.
- **Star map**: The places that belong to your missions, to other players and to corporations are now on the star map, each with its own icon.
- **Star map**: When a form is waiting for a place, clicking one on the chart picks it — you no longer have to aim at a planet.
- **Interface**: An objective now names the place it happens at and takes you to it on the chart.
- **Interface**: The goods and the units a contract asks for are chosen from the market's catalogue instead of typed in.

### Changed

- **Mining**: An extract now packs a single mineral: the button only lights up when one mineral holds a whole crate, and ore is counted in litres.
- **Interface**: The missions you issued are marked in the mission list.

### Fixed

- **Player**: Your character no longer lurches ahead when several position updates arrive at once.
- **Props**: The reworked shipping container is yellow again instead of black.
- **Props**: Stacked containers rest on each other again instead of sinking into one another.
- **Interface**: Interaction prompts no longer show through walls.
- **Vehicles**: A part behind a shut hatch can no longer be taken or seen through it.
- **Player**: Getting up from your bed no longer puts you through the wall into the next home, and you look ahead again.
- **Star map**: Your home shows over the storeys above it on the star map.
- **Star map**: The star map no longer drops the frame rate in a village.
- **Player**: The DataPad opens in god mode.
- **Performance**: The game no longer crashes when you quit it.
- **Performance**: The first ration, tool or place you meet no longer freezes the game a moment.
- **Server**: Passenger and delivery missions read your seat and your goods directly, instead of a presence refreshed once a minute without either.
- **Server**: Your position, a place and a mission zone are stored relative to their planet, so they no longer drift away from it as it orbits.

## [0.1.0-dev.202610211614] - 2026-10-21

### Added

- **Buildings**: Spawn homes are habitat containers, each with a bed, a bedside table and a wardrobe.
- **Buildings**: Container homes stand on several storeys, reached by walkways and stairs.
- **Buildings**: A container's plate shows its number, red when someone lives there and green when it is free, and its occupant's name is on the door.
- **Props**: Doors, drawers and the bedside lamp of your home open, close and light up, and everyone sees them as you left them.
- **Props**: The wardrobe's shelves take what you carry.
- **Player**: You can lie down on your bed and get up again.
- **Player**: Railings and fences can be vaulted over.
- **Star map**: Your home shows on the star map, from anywhere on its planet.
- **Interface**: Tapping a screen moves your hand to it with a touch sound.
- **Audio**: Container doors, wardrobes and drawers have their own sounds.
- **Buildings**: Every home has a shower, a toilet and a mirror.
- **Props**: The mirror shows the room and you in it, and its lights come on like a neon.
- **Props**: The shower and toilet lights come on when their door opens and go out once nobody is inside.
- **Buildings**: A mining village has about 250 homes.

### Changed

- **Interface**: Screens are clicked from closer.
- **Interface**: Furniture that is not yours shows a red prompt.
- **Props**: Doors stop when they meet a wall or a piece of furniture.
- **Interface**: The interaction prompt shows beside the crosshair.
- **Performance**: Only the homes near you are furnished, so a village of homes costs less to draw.

### Fixed

- **Graphics**: A village of homes no longer runs out of room for its shader effects.

## [0.1.0-dev.202610201627] - 2026-10-20

### Changed

- **Performance**: Servers stay smooth around busy villages: crowds of characters no longer recompute their route all at once.

## [0.1.0-dev.202610201544] - 2026-10-20

### Added

- **Interface**: The loading screen shows your place in the queue while the servers are full.
- **Props**: Bed
- **Props**: Bed table
- **Props**: Wardrobe
- **Props**: Shower Cabin
- **Props**: Restroom Cabin
- **Props**: Bathroom Sink
- **Props**: Mirror

### Changed

- **Props**: Standard shipping containers have their true dimensions, with collisions that match their shape.
- **Props**: Standard shipping containers cost less to draw from afar.

### Fixed

- **Props**: Standard shipping containers no longer vanish when seen from afar.
- **Props**: The yellow paint of the containers shows correctly again.

## [0.1.0-dev.202610192155] - 2026-10-19

### Fixed

- **Performance**: Game servers with nobody on them no longer use a full processor core each.

## [0.1.0-dev.202610192045] - 2026-10-19

### Added

- **Player**: A DataPad worn on the left wrist: raise it to read the services tablet on its screen, even at the wheel, and a green light with a beep tells you when something is waiting.
- **Vehicles**: Cruise control holds the speed you are driving at: set it with Ctrl+T, adjust it with the mouse wheel, and press either pedal to take back control.
- **Vehicles**: The truck's middle screen can show the star map or the rear camera, or stand by with the ARES Hauling logo: aim at it and press F to switch, for everyone aboard.
- **Vehicles**: Backing up shows the rear camera on the middle screen, whatever it was showing.
- **Vehicles**: The star map on the truck's screen is shared: when one passenger zooms or pans it, everyone aboard sees the same view.
- **Star map**: Buildings, dispensers, lifts, teleporters and vehicles appear on the star map, with their pictogram and their name on hover.
- **Star map**: The star map can be zoomed in down to the metre around you.
- **Star map**: The star map handles like an online map: drag to turn, right-drag to zoom, right-click to copy coordinates or drop a pin, Tab to search.
- **Audio**: The vehicle lift sounds an alarm at both landings while it is moving.
- **Audio**: Vehicle suspensions make a pneumatic knock when they take a bump, a pothole or a landing, heard by everyone around from that very wheel, louder and deeper the harder the hit.

### Changed

- **Vehicles**: Vehicles meet real air and rolling resistance: the engine keeps working at top speed, and thin air lets you go a little faster.
- **Player**: Your character starts and stops running more promptly, and moves smoothly instead of in small jolts.
- **Player**: Switching between walking and running no longer jolts the view.
- **Props**: Metal boxes, batteries and engines sound like metal when you pick them up and put them down.
- **Controls**: The speed limiter is now adjusted with the mouse wheel alone.
- **Audio**: Tyre noise grows louder and higher with speed, and fades out while the wheels are off the ground.
- **Audio**: Tyres scrubbing while you steer are quieter.
- **Vehicles**: The truck's headlights light the road ahead instead of a patch right in front of the bumper.

### Fixed

- **Vehicles**: Crates dropped into the truck bed are detected wherever the bed really is.
- **Star map**: Roads and canyons no longer jitter on the star map when zoomed in close.
- **Performance**: The game server slows down much less when many players arrive or when a region of the world moves to another server.
- **Server**: The game server no longer crashes at random while villages are being loaded.
- **Audio**: The driver no longer hears the tyres at full volume whatever the speed.
- **Vehicles**: The truck's rear-view screen shows the road behind the right way round, like the side mirrors.
- **Graphics**: Asphalt roads reflect the headlights instead of staying pitch black at night.

## [0.1.0-dev.202610161255] - 2026-10-16

### Added

- **Audio**: EVA thrusters hiss while you push yourself around in space, and players nearby hear it.
- **Audio**: Clothes rustle when you pick something up, work a door, get into or out of a seat, crouch or lie down.
- **Player**: Drivers hold the steering wheel with both hands, and their hands follow it as it turns.
- **Vehicles**: The dashboard power bar turns from green to red with the power asked of the motors.

### Changed

- **Vehicles**: Doors open when the hand reaches the handle, not the instant the key is pressed.
- **Vehicles**: The truck's driver sits a little closer to the steering wheel.

### Fixed

- **Performance**: The game server slows down less when many characters arrive at the same time.
- **Vehicles**: A truck falling off a cliff no longer adds speed and distance to its dashboard.
- **Vehicles**: Wheel dust stops when the truck leaves the ground.
- **Player**: Seated players can use screens again.
- **Audio**: Footsteps never play the same sound twice in a row.
- **Interface**: The credits list shows each author beside their work again.
- **Buildings**: The ration dispenser stands on levelled ground.

## [0.1.0-dev.202610151839] - 2026-10-15

### Fixed

- **Buildings**: The vehicle lift no longer has missing pieces at some distances when the structures draw distance is not at its default.
- **Player**: Stepping onto the vehicle lift no longer makes you flip over in other players' eyes, nor slows you down.
- **Performance**: No more short freeze when stepping onto the vehicle lift or entering a building.
- **Vehicles**: A truck driving onto the vehicle lift no longer gets stuck as if broken.

## [0.1.0-dev.202610142314] - 2026-10-14

### Added

- **PlanetTech**: New debug view of the safety nets under the ground (Settings > Debug), in red where the fallback floor pokes out of the terrain, in magenta where the fall catch rises above it.
- **Star map**: Below 6,500 km, the view follows the planet's rotation: the ground no longer slides away.
- **Props**: ARES vending machines: vehicle parts in the garage, rations in the mining villages, the mining tool at the cargo depot. Pick on the screen, wait for the delivery, take your items from the hatch.
- **Audio**: The vehicle lift is heard: its winch, the platform rolling along the rail, and a heavy clunk when it starts and stops.
- **Vehicles**: New truck dashboard, readable on its screen: speed, warning lights, a box per component bay, power gauge, batteries.
- **Vehicles**: An open door blinks and beeps on the dashboard, faster as the wind is about to slam it.
- **Vehicles**: "Stand up to fit or remove a part" when crouched or prone at a vehicle part.
- **Player**: Your own head now casts its shadow.
- **Interface**: The home screen says the game is in development and many assets are placeholders.
- **Vehicles**: Added a "vehicle_lift" folder and its contents to "addons" (scripts, models, textures, etc.)
- **Interface**: Added a test in guid_3d to ensure the presence of a viewport
- **Economy**: "My contracts" lists what you raised, and an issuer objective can be confirmed.
- **Player**: Auto-vault, climb and step-up: your character crosses obstacles automatically — vaulting over low ones, climbing onto ledges (including elevated platforms), and stepping smoothly up small obstacles that used to block you.

### Changed

- **Controls**: The torch has its own key, U (D-pad up on a gamepad): switching on the head lights no longer switches the torch on.
- **Controls**: Vehicle head lights stay on L and move to D-pad down on a gamepad.
- **Star map**: Canyons are drawn lighter and as curves, as the ground shows them.
- **Mining**: You no longer start with a mining tool: get one at the ARES Mining machine of the cargo depot. Press the action key to take it or to put it down; it stays yours.
- **Interface**: 3D screens are used with the crosshair: walking past a console no longer locks the view.
- **Props**: Small items on the floor can be picked up standing.
- **Vehicles**: Engine and battery parts show the same icons as the dashboard.
- **Buildings**: Teleporter: destinations grouped by type and sorted, bodies marked planet / moon / giant, works with a gamepad.
- **Buildings**: Building lights switch on at dusk (1900 lux), the garage is lit at night.
- **Weather**: Wind-blown dust takes the colour of the ground and fades between biomes; much cheaper, and gone high above the ground.
- **Vehicles**: Enabled the addon in project settings
- **Server**: Modified the "rollForward" parameter in global.json to allow the C# project to build if the SDK version is higher than recommended
- **Server**: The "websocket_url" line in "client.ini" was also modified; it probably shouldn't have been.
- **Interface**: Fold the services tablet's eleven apps into Social, Economy and Properties — eight tabs in the bar, Reports and System left in PLUS.
- **Star map**: Points of interest no longer ask for coordinates — take where you stand, or pick a point on the chart.
- **Economy**: Mission zones take a star system or one of your own POIs; the old scene and area kinds were always rejected.
- **Economy**: The group share line is on your own contracts only, and names the group.
- **Buildings**: Adjacent buildings: when two buildings are close enough for their flat areas to touch, the smaller one adjusts to the level of the larger one.
- **Vehicles**: Vehicle cab screens** (rear-view mirrors and dashboard) turn off when the engine is off and back on with ignition.

### Fixed

- **PlanetTech**: The canyon wall no longer has a large triangular hole next to the road.
- **PlanetTech**: The ground no longer flickers along the edge of the canyons.
- **PlanetTech**: The canyon under a bridge is no longer filled with ground.
- **Mining**: The depot belts carry rocks and crates to the end even when the server is busy.
- **Interface**: With a larger interface size, the settings no longer lose their left side off the screen: long setting names now wrap onto two lines.
- **Player**: Players no longer hop on the spot on sharp mountain crests and crater rims.
- **Vehicles**: A truck parked on a sharp mountain crest is no longer dropped back onto it over and over.
- **PlanetTech**: On Tarsis 3, no more holes in the ground beside the roads that run along the edge of a crack.
- **PlanetTech**: On Tarsis 3, the small steps and slits where two stretches of ground meet are gone, in the open as in the villages.
- **Interface**: Long audio device names no longer push the Audio settings off the left of the screen; they are shortened, and shown whole on hover.
- **Interface**: Right after launching the game, Settings, Credits and Back work again in the main menu.
- **Player**: A player who left the game crouched, prone, floating or at the wheel is no longer stuck in that posture on reconnecting.
- **Mining**: Players no longer spawn with the mining drill on their belt before taking one from the ARES Mining machine.
- **Buildings**: Players no longer stay on "Spawning" near the cargo depot, whose ground was rebuilt without end.
- **Star map**: The debug panel shows over the star map again.
- **Star map**: Canyons no longer show darker blocks where they meet.
- **Interface**: Play hints no longer cover the chat or the voice buttons; Escape closes the tablet opened with F2.
- **Interface**: Fix the tablet drawing nothing: a mounted section was nested too deep and was given no height.
- **Props**: Cargo depot shelves: each depot creates its 193 network shelves only once, and a saved flag prevents them from being recreated upon server restart.
- **Buildings**: Building aprons: the flat area around a building is no longer deformed by neighboring buildings.
- **PlanetTech**: Ground texture: it no longer stretches on steep slopes around buildings.
- **Social**: Fix players showing as offline in the contacts list and on profiles: the client now uses the
  token's `sub` as its player id, instead of a random UUID regenerated on every session. This also
  stops the duplication of profiles (`Player_xxxxxxx`) on each reconnection.
  Fix player names in social: they now come from the account (`preferred_username`) instead of the
  generated pseudo sent by the game server.
  Fix presence location reporting the planet's network name: a player on SandBox now reports
  `tarsis · tarsis_3` instead of an empty system and an unknown scene.
  Fix the chat not opening with F12. The chat was never connected to the message broker, so no
  message could be received or sent.
  Private messages: pin one conversation at a time in the message box, showing the correspondent's
  name. The header is clickable and lists every conversation, those with a new message first, and
  can be closed with the ✕.
  The message log now shows only the pinned conversation instead of mixing every private message
  together.
  Write to a contact straight from their card, with Enter sending, without leaving the card.
  Social notifications (friend request, friend request accepted, corporation joined) now appear as
  a stack at the top of the screen. Clicking one opens the screen where it can be handled.
  Diagnostics: a new panel block showing the chat broker connection and the voice room, refreshed
  every second while the panel is open.
- **Interface**: Pause menu** no longer lets the character move, act, drill, or look around while it is open.

## [0.1.0-dev.202610112359] - 2026-10-11

### Added

- **Weather**: The wind now blows dust across the plains: it streams around you, veils the distant relief and glows in the beams of lamps at night.
- **Weather**: Footstep and tyre dust drifts with the wind.
- **Weather**: You hear the wind, muffled in a cab or behind walls.
- **Graphics**: New "Wind-blown dust" setting (Off / Low / High).
- **Weather**: Vehicles and players now raise dust from the ground: a trail behind the truck's wheels and a puff at each step, thicker on sand and dirt, lighter on rock, none on metal. The truck's headlights now cast shadows.
- **Graphics**: Other planets and moons now show their atmosphere from afar: a hazy world looks brighter, a thick one paler or whiter, and the air's edge glows once it is large enough on screen.
- **Social**: Add client connectivity to the game service
  Add social service
  Add economy service
  Add mission service
  Add inventory service
  Add market service
  Create an interface (F3) with applications that call these services
  Initialized code allowing the Godot server to authenticate with Keycloak to access internal service APIs
- **Interface**: A short list on the left of the screen shows the keys you can use right now — on foot, at the wheel, carrying, with the drill — and learns: each line goes once you have used its key, and the next ones (speed limiter, walking pace, roll…) come after the basics.
- **Star map**: The star map shows its controls the same way, on its left.
- **Audio**: A separate volume for the menu music (Settings > Audio), and the music no longer cuts off when you arrive in a town.
- **Controls**: Accelerate and slow down at the wheel have their own controls: put them on the gamepad triggers without changing how you walk.
- **Vehicles**: An open vehicle door now slams shut once you drive fast enough — sooner in thick air, later up on the plateaus.
- **Graphics**: Every planet and moon with an atmosphere now has its own sky.
- **Buildings**: Mining villages get container yards, stacked up to three high, and ore skips.
- **Buildings**: Factory cities: industrial zones with mining depots, cargo depots, garages, two teleporters and container yards.
- **Buildings**: Every mining village has a teleporter cabin, and the orbital station has its own again.
- **Buildings**: Village buildings wear neon signs (garage, teleporter, cargo and mining depots), in your language.
- **Buildings**: Mining villages get floodlights, lampposts and crates; the floodlights' generators hum.
- **Controls**: New controls help: press F1 (or hold View on the gamepad) to see your keys, with what each one does.
- **Interface**: New Credits screen in the main menu and the pause menu: everyone who made the game's music, sounds, models and textures, scrolling like a film's credits with one of the community's tracks playing.
- **Interface**: Every track on the Credits screen has a play button to listen to it.
- **Audio**: Ten new music tracks: in space, in the wild, in the menu, and in the mining and factory villages, which had no music until now. Tracks whose author is unknown say so in the credits: if one is yours, contact us on Discord.

### Changed

- **PlanetTech**: The terrain cache is moving to v60 to account for re-exported roads.
- **Performance**: Each export (server, Linux, Windows) receives its own build number (date, time, and random number), which invalidates the chunk cache upon the first launch. In the editor, there is no number, and nothing changes.
- **PlanetTech**: QGIS modifications: new POI types, auto-filling of population/radius, and zones colored by rock type.
- **PlanetTech**: New tarsis_3 export from QGIS.
- **Mining**: Rock weight: a factor reduces rock density (WEIGHT_REDUCTION_FACTOR, set to 25). They are lighter, can be carried sooner, and require fewer cuts.
- **Mining**: Rock color: rocks take on the color of the ground where they spawn, including its brightness and matte finish. Broken pieces retain this color.
- **Vehicles**: The truck reaches the same top speed whatever the number of motors fitted (about 100 km/h); more motors mean more pull on slopes, not more speed.
- **Vehicles**: The truck still slows down by itself when you release the accelerator.
- **Star map**: The star chart now opens inside the DataPad's Navigation tab (F2, or F3 ▸ Navigation), in the tablet's frame.
- **Controls**: The DataPad (F3) now appears in Settings > Controls under its name, in the controls help (F1) and in the play hints.
- **Player**: Developer free-flight renamed "God mode": the mouse wheel now changes its speed (shown at the top of the screen), and the middle mouse button lands you on the ground below; your own body is hidden while flying.
- **Performance**: Village buildings are now streamed in rather than all being built at once;
- **Buildings**: $BoxDetectorEnd removed from mining_depot.gd;
- **PlanetTech**: Feat(planet), your work in progress (85 files): longitude convention aligned with QGIS, along with the corresponding scenes and tests, plus the new tarsis_3 export and its re-baked grade_profiles.pack.
- **Vehicles**: The decelerate key now brakes while rolling forward and only backs up once stopped, and the brakes stop a loaded truck as hard as an empty one.
- **Vehicles**: Vehicle parts: "Fit" shows in green, "Remove" in yellow, and every interaction prompt sits on a dark patch that keeps it readable.
- **Vehicles**: Get into a vehicle by looking at its seat through the open door, then pressing the action key.
- **Buildings**: Street lamps, floodlights and neon signs now switch on when it gets dark, not only at sunset: in the valleys under the corundum veil they light up in broad daylight.
- **Buildings**: Brighter floodlights.
- **Props**: Containers carry the ARES logo and keep their detail much further away.
- **Buildings**: Street lamps, floodlights and signs come on at dusk and go off at dawn, one after the other.
- **Vehicles**: The truck can be started and stopped at any speed, and its engine revs now follow its wheels.
- **Vehicles**: A vehicle's parts can no longer be removed while its engine runs.
- **Audio**: Footsteps on sand, dirt and gravel play a placeholder sound for now (their sounds had no known source).

### Fixed

- **Mining**: Carrying: a broken piece is now held by its actual center, rather than the origin point of the original rock. It no longer appears offset in your hands and rotates on its own axis.
- **Mining**: Rock lighting: texture relief has been corrected. A rock no longer appears entirely bright or entirely dark depending on how it is placed.
- **Vehicles**: The truck's motors and batteries now fit their hatches (60 × 40 × 30 cm) instead of sticking out of the truck's side.
- **Player**: Fixed the respawn point at the house exit; it used to launch us into space.
- **Interface**: Main menu: the outpost stands upright again after the map re-export, the figures and trucks rest on the ground instead of sinking into it, and the lampposts are now large floodlights.
- **Performance**: No more 400ms stutter every 2 seconds on the client side;
- **PlanetTech**: The bake tool and hole_probe.gd have been fixed.
- **Graphics**: Planets and moons seen from orbit are now fully lit: no more black squares over rocky or grassy regions, and no more grid pattern in the air over hazy worlds.
- **Graphics**: Fixed the sunlight not following the time of day or the ride while seated in a vehicle, and jumping when getting out.
- **Server**: Fixed a game crash under certain conditions
- **Vehicles**: The truck no longer has a light inside its cabin.
- **Star map**: Clicking a planet, moon or point of interest shows its info card again.
- **Props**: Containers now stand in levelled storage yards in the mining villages and factory cities, and no longer float or sink on slopes.
- **Buildings**: Teleporting to the orbital station works again.
- **Props**: Crates can no longer be picked up by hand, and the "Carry" prompt only shows on what you can carry.
- **Player**: Your torch beam is no longer cut by the shadow of your own shoulders.
- **Vehicles**: Server no longer crashes when a battery is removed.
  batteries() and the vehicle display now ignore batteries that have already been removed.
  The dashboard display no longer runs on the server, eliminating "String formatting error" spam.
  fix(vehicle): an installed part no longer collides with its truck.
  Parts (battery, engine) disable collision with their truck upon creation, preventing the truck from flying off when changing servers.
  fix(server): trucks continue moving when changing servers.
  At the border, the transferred truck resumes its previous state and speed (this does not apply when loading from the base).
  Speed ​​is applied as soon as the truck is no longer frozen, within a 1.5-second limit.
  An active copy is adopted, preventing the driver from being "rubber-banded" back.
  The "no ground" freeze is lifted upon adoption.
- **Player**: The character could keep walking up a slope after the key was released.
- **Interface**: Screenshots taken after resizing the window were cut off.
- **Controls**: On AZERTY and other layouts, the F1 help lit the microphone key at the wrong place.
- **Controls**: Dev: the + / - time keys change the hour instantly again.

## [0.1.0-dev.202610042359] - 2026-10-04

### Added

- **Server**: New system when create new server (server meshing dynamic) and send items and players on the new server
- **Buildings**: Add garage
- **Vehicles**: New: the T1 battery. The truck now runs on energy: it will not start without a charged battery, and a battery empties as the motors pull (slopes and heavy loads drain it faster).
- **Vehicles**: A truck uses one battery at a time and moves on to the next when it is empty; the battery in use cannot be removed while the engine runs.
- **Vehicles**: Each battery shows its charge (in kWh) on its side, and the truck's dashboard shows one bar per battery with its percentage (green, orange, red).
- **Vehicles**: Batteries can be spawned from the spawn wheel.
- **Audio**: New music: "Balade" (LRC), "A starry night" and "Meloncholia" (Koothka), "EVA Atmo 1" (Solstium), "Syd where are you" (spaceman), in EVA, space stations and the wilderness.
- **Star map**: Every control (click, double click, right click, middle click, wheel, gamepad) can now be rebound in Settings > Controls, and the help line at the bottom of the map shows your own keys.
- **Star map**: The gamepad's X button resets the view.
- **Vehicles**: The truck has a registration plate.
- **Audio**: New music in the wilderness, by Plx.
- **Buildings**: POI Villages: The server generates village buildings and can activate the village when Horizon requests housing for new players.
- **Buildings**: Added a basement area and a connecting staircase leading down to it.
- **Graphics**: Created a new led_panel_1x1m.tscn light scene.
- **Graphics**: New in-game benchmark (Settings > Graphics > Benchmark): the view turns slowly on the spot while each graphics option is lowered in turn, then your settings are put back. It writes a report of what each option costs on your machine (also copied to the clipboard) to send to the team; "Open folder" shows the reports.
- **Controls**: Gamepad support: play with a controller (Xbox layout by default), rebind its buttons in Controls (separate Keyboard / mouse and Gamepad columns), and on-screen prompts follow the device you use.
  Menus can be driven from the gamepad: D-pad / stick to move, A to confirm, B to go back, LB / RB for categories, LT / RT for the top bar.
  The star map shows longitude, latitude and altitude under the cursor near a body.
  FPS / GPU shown in the settings tab row; new Interface volume slider.
- **Audio**: Music now follows where you are: menu, space, points of interest and places with their own music, with cross-fades between tracks.
- **Audio**: New tracks: Beyond the Horizon, Tin Can.
- **Audio**: Footsteps on metal.
- **Audio**: Debug panel: a Music section shows which track plays and why.
- **Server**: Added ESG (EntityStreamingGodot)
- **Star map**: Star chart (F2): the canyons now show, as real relief near the ground and as dark strips from higher up.
  Star chart: tunnels and bridges are marked on roads and railways when you are close enough (about 30 km up); railways are drawn with their sleepers.
  Star chart: points of interest that overlap are grouped under one marker with a count; they separate as you zoom in, and clicking a group zooms onto it.
  Star chart: over a selected orbital station, the middle mouse button now orbits around the station.
  Fixed: roads and railways on the star chart were cut into pieces when seen from high up.
  Controls: you can now bind key combinations (Ctrl, Alt, Shift + a key) and any mouse button, the wheel click included.
  Controls: a combination no longer also triggers the action bound to the key alone (Ctrl+E no longer fires E).
  Graphics settings: the frame rate and GPU time are shown at the top of the tab, colour-coded; the hour slider is back in the menu.
  Fixed: the Medium ground detail lost the hex tiling of the terrain.
  Debug panel: the Server box lists every zone as a table that scrolls on its own.
  Truck: gentler steering.
- **Interface**: New setting: interface size (Settings > General).
- **Interface**: The main menu is now a live scene on Tarsis 3 at sunrise, with an outpost, workers and trucks on the road; the camera moves with each menu screen. It can be switched off in Settings > General.
- **Graphics**: A tuning scene to compare the graphics options on real ground, at any hour, from Settings > Graphics or the home screen.
- **Interface**: A progress bar on the loading screens.
- **Graphics**: New graphics options: presets (auto-detected for your GPU on first launch), FSR 1 / FSR 2.2 upscaling, render scale, MSAA / FXAA / SMAA / TAA, shadow quality, SSAO / SSIL / SSR, bloom, anisotropic filtering, debanding, atmosphere and ground quality, and terrain / buildings / vegetation draw distances. Every option explains itself on hover.
- **Graphics**: An in-game graphics panel (Settings > General) to compare options live, with FPS and GPU time; hold AltGr to use the mouse.
- **Interface**: The screenshot and video folders open from the top of Settings > Graphics.
- **PlanetTech**: Organic edges: meandering (domain warp) and eroded edges (fBm)
- **PlanetTech**: [Volcanoes] New pack types: volcanoes (8), lava flows (9), fumaroles (10), drawn in QGIS
- **PlanetTech**: [Volcanoes] Volcanoes: 5 presets (stratovolcano, shield, caldera, cinder cone, dome), client-side lava lake and plume
- **PlanetTech**: [Volcanoes] Lava: never flows uphill (DESCENT rule); shader states: active / cooling / solid
- **PlanetTech**: [Volcanoes] Fumaroles: deterministically placed events, gas deposits in vertex colors
- **Performance**: [Performance] Pre-calculation: a new tool, `tools/bake_grade_profiles.tscn`, calculates line profiles, crevasse crossings, and bridge decks once and for all. It writes them to `grade_profiles.pack`, which the game loads at startup: 827 ms instead of several minutes.
- **Buildings**: New: Palaka-Pital Orbital Station, on a real orbit around SandBox (400 km, 1 h 44 per orbit), reachable by teleporter and with a cabin aboard to come back, with rings that turn to give their floor gravity.
- **Player**: New: EVA with real inertia: roll (A/E), up/down (Space/Ctrl), brake (X), a new EVA tab in the key settings, a floating animation, and orbital drift beside a station.
- **Star map**: New: star map shows stations, a view cone, and opens on you the first time and after you travel.

### Changed

- **Vehicles**: Trucks now leave the factory with two T1 motors and a T1 battery.
- **Star map**: Its debug numbers moved to the debug panel, behind their own switch in Settings > Debug.
- **Controls**: Mouse buttons are named in your language in the controls page.
- **Player**: No more head bob: the first-person view stays steady when walking, running, standing still or turning on the spot, while still lowering when you crouch or lie down.
- **Interface**: The "Gamepad detected" window's OK looks like a button.
- **Interface**: Every setting in the Godot inspector now explains itself when hovered (for creators).
- **PlanetTech**: On a first launch, the ground around you appears first instead of the distant landscape.
- **Performance**: The terrain loads about three times faster on a first launch or in a new area.
- **PlanetTech**: When flying fast, new ground is drawn in less detail so it keeps up with you; ground you have already seen stays detailed, and full detail comes back when you slow down.
- **PlanetTech**: The terrain where you look now comes in first.
- **Player**: Smoother take-off and stopping when flying fast.
- **Performance**: The terrain loads about three times faster on a first launch or in a new area: its data is now downloaded over several connections at once.
- **Performance**: Server performance: TPS has risen from around 7 to 55, and player logins are no longer delayed.
- **Performance**: Stuck NPCs: They now space out their retry attempts, reducing navigation requests by approximately tenfold.
- **Performance**: NPCs awaiting a path: They switch to standby mode—just like inactive NPCs—to save on physics processing.
- **Graphics**: Updated the led_panel_1x0.3m.tscn light scene (including a light intensity adjustment).
- **Performance**: Much higher frame rate in an atmosphere: the sky and the haze are computed with a precomputed table instead of a per-pixel loop (about 41 → 70 fps at Ultra on an RTX 3090 at the spawn).
- **Performance**: Fewer periodic hitches from the planet's rotation.
- **Performance**: Truck dashboards and the star map are no longer redrawn when nobody looks at them.
- **Controls**: Mute all game sound (N) and mute your microphone (M) are now listed in Controls > General and can be rebound.
- **Interface**: The chat and the HUD are hidden while the pause menu is open.
- **PlanetTech**: Chunk disk cache: the version has been bumped from v56 to v58, so old chunks with holes or offsets are being rebuilt.
- **Interface**: New menu layout: a bar across the top with the logo, settings in tabs, smaller text, and the scene visible beside the settings.
- **Interface**: Esc in game opens the settings directly, over the game.
- **Interface**: Debug options moved to their own Debug tab.
- **Interface**: The menus fit a centred 16:9 area on wide screens, and follow a switch between windowed and fullscreen.
- **Interface**: The home and pause menu buttons share one look; the home buttons stand on one row.
- **Interface**: The debug panels (Alt+²) are now one panel on the right that never overlaps itself, with the ground, movement and vehicle readouts in it, and the number of terrain chunks on screen.
- **Interface**: The dev-clock warning now appears in that panel.
- **PlanetTech**: [Crevasses] Clean vertical walls: corrected quad diagonals, 1.6-step snap range, wall-specific normals
- **PlanetTech**: [Crevasses] Integer hash instead of sine: bit-identical results across all platforms
- **PlanetTech**: [Crevasses] Bit-exact C# counterparts (TileFrameNative, CrackVoronoiNative)
- **PlanetTech**: [Volcanoes] Crater rim lowers on the flow side: lava spills over by 2m instead of carving a 203m canyon
- **Performance**: [Performance] Line carving in C# (GradeCarveNative): 32 → 12 µs per call
- **Performance**: [Performance] Chunks beneath a lava flow: 30–50% reduction in generation time
- **Performance**: [Performance] Indexed stale chunk pass: 200–440 ms → 1–5 ms (fixing the 1–3 FPS drop near lava)
- **Performance**: [Performance] Chunk disk cache read/write off the main thread: ~330 ms/s → < 7 ms/s ms/s
- **Performance**: [Performance] Chunk construction near a line: it now reads only the relevant section of the profile instead of traversing the entire line (212,000 nodes for the loop rail). The result is bit-for-bit identical.
- **Performance**: [Performance] Memory: terrain samples taken every 5m are discarded once the profile is calculated, freeing up ~140 MB.
- **PlanetTech**: [Performance] Stale data: if the baked data no longer matches the source data (new export, modified crevasses or roads), the game recalculates it and displays a warning. A test fails, and `link_modifiers.py` reminds the user which command to run again.
- **Server**: [Miscellaneous] Lint limit raised to 6,000 lines; two new test suites added (profile splitting, baking).
- **Controls**: Changed: `action` moved from E to F, and the separate `interact` key is gone: F does one thing at a time.

### Removed

- **Graphics**: The graphics tuning scene is gone: the settings now show the scene beside them.
- **PlanetTech**: [Volcanoes] Removal of old volcanic biomes (migration script provided)
- **Buildings**: Removed: the teleporter's Return button.

### Fixed

- **Server**: If your body leaves the scene tree during a transfer, it is placed under the recreated truck (or under the planet).
- **Server**: You sit back behind the wheel, and the camera returns to you. You no longer see through another player's eyes.
- **Server**: The seat is vacated before a transferred driver is erased, and their body is removed from the truck.
- **Server**: The truck is destroyed at least two physical frames after its driver, and removed from physical space beforehand. This should fix the Godot server crashes.
- **Server**: The driver registered in the database is now the actual occupant of the seat. A departing driver is erased after 10 seconds.
- **Vehicles**: Engines put back into a truck stay in their bay after a server restart.
- **Performance**: Far fewer hitches when walking and driving: the terrain's level of detail is now worked out in the background.
- **Performance**: Flying fast (EVA) no longer freezes the game for seconds while the terrain catches up.
- **PlanetTech**: No more holes blinking in the ground ahead of you while you move.
- **Performance**: No more freeze when you fly away from a busy area.
- **Interface**: Fixed a crash a few seconds into the main menu on a first launch.
- **Performance**: No more long freeze when slowing down or arriving over ground you have already seen.
- **Buildings**: Terrain: On slopes, buildings sit flush on their platforms, and the ground between them no longer has a jagged, saw-tooth appearance.
- **Graphics**: Building lamps no longer blink: only the nearest lamps cast shadows (the others still light), which is also faster at night.
- **Interface**: Main menu: trucks stand on their wheels and the workers' feet are on the ground.
- **PlanetTech**: A planet body waits for its terrain collision before turning dynamic
- **Controls**: N and M could not be typed in text fields, such as the controls search box.
- **Interface**: Settings: the line under the pointer is highlighted again, and the background behind the settings is darker and fades out more smoothly.
- **PlanetTech**: Holes in front of the teleporter: in the village, terrain vertices are no longer offset toward the edge of an un-excavated fissure, and the terrain around buildings connects seamlessly again—both visually (mesh) and physically (collision).
- **PlanetTech**: Step between chunks: on either side of a trimmed tile boundary, both chunks now read the same height. The 24.5 cm step is gone, in both GDScript and C#.
- **Interface**: Tooltips are readable: dark background, wrapped text.
- **Interface**: The menus did not resize when switching between windowed and fullscreen.
- **Performance**: The game could freeze when entering the universe from the main menu.
- **Interface**: The dev clock offset carried over to the next connection.
- **Controls**: Holding AltGr made you sink in EVA; F7 photos showed the graphics panel.
- **Performance**: [Performance] Performance bug fixed: the modifier tile cache performed a linear traversal—under a lock—every time a height was read. Threads were blocking each other, and performance degraded over time.
- **Player**: Leaving a planet's air no longer drops you in the middle of the system.
- **Props**: A crate carried through the teleporter (or a truck's load sent to another body) is no longer deleted and can be put down.

## [0.1.0-dev.202609272359] - 2026-09-27

### Added

- **Vehicles**: Progressive steering. Tap or hold the arrows to turn the wheels little by little; they keep their angle when you let go, and straighten up gently while rolling.
- **Vehicles**: Speed limiter. T turns it on or off, Alt + mouse wheel sets the limit in 5 km/h steps. Shown on the dashboard: green when on, red while it holds the truck back.
- **Vehicles**: Odometer on the dashboard, kept across sessions and server restarts.
- **Interface**: F7 takes a photo without any interface; F8 takes a screenshot with the debug panels for bug reports. Both are saved in the game's screenshots folder and copied to the clipboard.
- **Interface**: Settings › Video: a button opens the screenshot gallery.
- **Star map**: The star map now draws real ground: relief at its true height, coloured by the rock it is made of, with its mountains, its roads and its railways. Towns show how high they stand. The ground refines as you approach and fills itself in from the tile service, and it no longer claims detail it does not have.
- **Graphics**: Objects resting on a planet now blend into the ground instead of meeting it on a hard cut line: the terrain's own colour and texture rise over the base of buildings, rocks, crates and props, with an irregular, wind-drifted edge. Interior walls and flat surfaces are left clean, and the band is lit like the ground it imitates, so it no longer darkens against a shaded wall.
- **Interface**: Added a language setting (Automatic / English / French) under Settings ▸ General, applied immediately and remembered between sessions.
- **Vehicles**: The driver's dashboard now shows the slope you are actually on next to the steepest one your engines can climb, so you can see how much is left. And vehicle components are marked with a pictogram of what they are — readable from either side of the truck, and from above when one is lying on the ground.
- **Vehicles**: Vehicles are powered by engines you can actually see. The T1 motor is an object you pick up, carry and bolt into one of the truck's four hatches — and what is fitted is what decides how hard it pulls, how steep a slope it climbs and how fast it gets there. Take one out and the truck suffers; take them all out and it will not start. A new Settings option hides the driver dashboard.
- **Buildings**: Added a teleporter cabin for testing: pick a system, a body and a point of interest from its screen,
  or type a longitude, latitude and height, and you are put down on the ground there. Vehicles parked
  in the cabin and anybody standing in it travel with you, and RETURN brings you back. Replaces the old
  seven fixed pads. Known limitation: leave the vehicle before jumping — a seated passenger's own view
  and controls may not survive the trip yet.

### Changed

- **Performance**: Enhance performances on chunks
  Enhance starmap
  add/fix CI for GUT tests
- **Interface**: F6 recordings are now saved in screenshots/records.
- **PlanetTech**: Update road to can't have more than 10 degres of slope
- **Interface**: The in-game HUD is now translated in English and French. Interaction prompts show the key you actually bound, on your own keyboard layout, instead of a hardcoded one.
- **Interface**: The menus are now fully translated in English and French. Keybindings are grouped into families (General, On foot, In a vehicle, In flight, Debug), and settings rows highlight under the pointer.
- **PlanetTech**: Manage snap to planet surface + update terrain mesh in editor and runtime
- **Performance**: Players optimization when have many players near me
- **Mining**: Rock impurities: mountain-driven colour and ore for every corundum
- **PlanetTech**: Update montain to have canyon on corundum zones. Fix border of canyons and finish in the begin of mountains

### Fixed

- **Controls**: A mouse binding with a modifier (e.g. Alt + wheel) lost its modifier once remapped.
- **Interface**: Debug panels showing "Soon™" right after being turned on.
- **Interface**: Standing at a console no longer drags your view towards it. Lean the pointer on the edge of the window to look across a screen too wide to take in at once, the view holds still while you read, and typing into a field no longer triggers gameplay keys — Escape hands the keyboard back. Panels now redraw only when they are visible, and a keystroke reaches the console you are using instead of every screen in the world.
- **Star map**: The teleporter and the system chart list the planets again in exported builds.
- **Audio**: Footsteps on sand and stone now play their own sounds instead of an error marker. Footsteps on metal still play that marker, pending a freely licensed replacement.
- **Vehicles**: Fix problem with seat in the vehicule
- **Vehicles**: Vehicle safety mechanism fix: it does not appear to rise high enough above the chunk when passing underneath it.

## [0.1.0-dev.202609202359] - 2026-09-20

### Added

- **Server**: [server] add secutiry for vehicle (like players)
- **PlanetTech**: Add mountain
- **Server**: Server performance profiling setup ([debug] perf=true): frame breakdown ([Perf/frame]), script-based attribution ([Perf/bands], opt-in), node census, Horizon messages, NPC tick breakdown—each of these issues was identified using this tool.

### Changed

- **Server**: [server] Increase number of items managed in jolt
- **Server**: Atomic file cache for server meshing dynamic (collision mesh for server)
- **Performance**: Shared navmesh cache (NpcNavCache): 72m tiles on a grid, one map per 5×5 cell block to allow roads to span tiles; geometry collected via physics queries and extracted on a worker thread; TTL, invalidation, eviction; parked trucks carve out the mesh.
- **Performance**: Lightweight NPCs: interleaved 30Hz tick, unnecessary sub-trees disabled server-side (UI, mining tool, raycasts, NavigationAgent3D), replication only when the pose changes.
- **Performance**: Reduced overhead: static props and parked vehicles at 6Hz, cached HEALPix rings for pins, time-sliced ​​pin scanning, mining logic running without the NPCs.
- **Performance**: Measured: 47 NPCs → from 5 fps / 43 TPS to 60 / 60; 93 NPCs → 60 TPS.

### Fixed

- **Server**: [server] Fix stdout
- **Performance**: Problem: 50 to 90 walking NPCs were dragging the server down to 5 fps. Each NPC was baking its own navmesh (analyzing the entire planet on the main thread, Recast bake at 0.1m, re-baking every 18m).
- **PlanetTech**: Fix chunk problem
  fix player safety mesh for tunnels
  Optimizations, prevent draw rail and roads too far away and it's not visible
  fix floor of tunnel
- **PlanetTech**: Embossing highway
  fix enable debug items
  fix hex-tiles AMD cards

## [0.1.0-dev.202609132359] - 2026-09-13

### Added

- **PlanetTech**: Planet tech wth roads, QGIS export, refactoring
- **PlanetTech**: Editor only: a "Fly in planet frame" toggle in the 3D viewport toolbar flies the view over a body with up always up and forward following the curvature, instead of the world-aligned camera that goes sideways away from the pole.

### Changed

- **Performance**: Enhance calculation of chunks from -26 to -66 %
- **PlanetTech**: Usage of tiles (points) into a web server and use it as streaming
- **Performance**: Enhance client perf debug

### Fixed

- **Vehicles**: Fixed the passenger's seated view sitting too low in vehicles: the driver and passenger poses place the head differently, and each now has its own eye height.
- **Vehicles**: Players riding a vehicle now belong to that vehicle's frame: the ride is smooth for driver and passenger alike, and their position is no longer re-sent over the network on every tick while the vehicle moves.
- **Interface**: The debug panel now shows the real altitude above the reference sphere alongside the height above the ground, and player coordinates keep updating while riding a vehicle.
- **Interface**: Fixed the pause menu opening over a game that kept running (the camera still turned underneath), being unable to leave Settings > Controls with Escape, and player name tags staying at standing height while crouched or prone. Remapped keys are applied again at startup instead of only after opening the controls page. Escape now cancels a key rebinding instead of being bound, and the jump binding is named "Jump / Vault".
- **Player**: Walking at the top of the mouse-wheel range no longer breaks into a jog: the whole range is a walk, played faster, and only sprint changes gait.
- **Vehicles**: Players sitting in a vehicle are now shown seated to everyone, including players who connect or come into range after they sat down.
- **Performance**: Fix client locked at 6 FPS: LiveKit mic queue size was in ms, not samples
  add debug code
- **Player**: The first-person view no longer swings off centre as you look around, and you no longer see your own neck when running or turning your head.
- **Player**: Low steps, kerbs and stairs are climbed reliably, including through doorways and under low ceilings where they used to block you.
- **Vehicles**: Trucks no longer tip over in a hard turn, their wheels now move with the suspension for everyone who can see them, and their tyres are audible — scuffing as you turn on the spot, rolling as you pick up speed. The mini truck comes with a new model and four interchangeable beds.

## [0.1.0-dev.202609062359] - 2026-09-06

### Added

- **Performance**: Users can activate perf debug in logs when have few FPS
- **Audio**: Footsteps and dropped crates now sound like the surface they are on — metal, sand, stone, concrete — instead of one sample everywhere. Crates are heard when lifted and when they land.

### Changed

- **Player**: Players are now represented by a proper character model instead of the placeholder mannequin, with all existing animations preserved. The flashlight is attached to the head, so its beam follows the body.
- **Player**: Vaulting and climbing now happen when you PRESS JUMP in front of an obstacle, instead of on their own as you walk into one. Stairs and low steps are still walked up automatically.
- **Vehicles**: You can no longer board a vehicle with your hands full, and boarding puts your tools away.
- **PlanetTech**: Sandbox is now the third world of the Tarsis system, closer to its star and shielded by its corundum veil; Gaea takes the fourth orbit. Sandbox and its moons Korax and Xarok are renamed accordingly.
- **Graphics**: The sky is now computed from each world's real atmosphere — its gases, its pressure, its dust —
  instead of a painted gradient. Sunsets, the colour of distance and the haze on far mountains all
  follow from the same physics, and change from one planet to the next. Two bugs that lit the world
  at night, making buildings and distant peaks look backlit after dark, are fixed.

### Fixed

- **PlanetTech**: Fix bridges
  disable spawn by player
  modify possibility of spawn rocks on chunk from 70% to 90%
- **PlanetTech**: Fixed cliff detection on planet surfaces: steep faces are now correctly identified everywhere, instead of the whole star-facing hemisphere being rendered as cliff and genuine vertical faces being missed.
- **Star map**: The system chart (F2) and the debug readouts now work while seated in a vehicle, and the chart is properly modal: nothing else reacts while it is up, and the truck coasts instead of keeping your last throttle.
- **Controls**: Alt+L and Alt+I no longer switch the head lights and the engine on and off along with their debug tool.
- **Audio**: The SFX volume slider now affects every sound in the game, and a sound's own volume setting works even when it comes from your own hands or feet.
- **Vehicles**: A truck left with a door open no longer ejects you when you try to sit in it.
- **Server**: Fixed the game server sometimes starting with no world at all, which left players unable to move.
- **Server**: Fix rotation and player exit zone (gorc)

## [0.1.0-dev.202608232359] - 2026-08-23

### Added

- **Star map**: The planets and moons of the Tarsis system travel their real orbits, and a new system chart on F2 shows where everything is — including you.
- **Graphics**: Nights have a starry sky, and dusk now lasts, fading over the point where the star set.
- **PlanetTech**: Addition of kilometer markers (placed by hand, so it's approximate)

### Changed

- **Performance**: Limit threads for server to enhance performances on the kubernetes
- **Server**: Update server godot version to 4.7, missed to use 4.7 like the client ;(

### Removed

- **Interface**: The developer spawn wheel, the prop cleanup tool and EVA free-flight are no longer available in game, and their shortcuts no longer appear in the control settings.

### Fixed

- **Interface**: Fix loading page indefinitely
- **Performance**: Server performance near cities is greatly improved, and players and vehicles no longer tremble on the spot.
- **Vehicles**: Trucks placed in the world now actually appear, instead of silently falling through the ground before anyone could see them.
- **Player**: Spawning no longer drops you through the floor of your habitation on the first connection after a server restart.
- **Interface**: 3D screens, like the mining depot's, can be used again: the pointer no longer trembles or snaps back to the middle of the screen, and buttons can be clicked anywhere on the surface.
- **Buildings**: Walking through a teleporter pad now shows up correctly for the other players.
- **Server**: Fix build and version of the build. Now it's same for linux and windows client (try fix launcher and update the game)

## [0.1.0-dev.202608162359] - 2026-08-16

### Added

- **Server**: Add NPC management
  Add propsync (network object)
- **Audio**: New sounds: the three vault types, the mining perforator (drilling loop, end, fail, equip/unequip), the player torch, and truck head lights / electric engine.

### Changed

- **Player**: Walking, sprinting and crouching now move at the speeds described in the design doc, and the mouse-wheel walk speed steps smoothly between 0.5 and 3 m/s instead of jumping around.
- **Social**: Chat: shown by default, clearer message order, and readable on bright backgrounds.
- **Interface**: The on-screen sound/microphone icons sit in the bottom-left corner and are smaller.

### Fixed

- **Interface**: Emote wheel (T) no longer spawns a prop when the spawn wheel (Alt+T) was used before.
- **Player**: Repeatedly jumping while sprinting no longer builds up unlimited speed; a jump now carries the momentum it took off with.
- **Player**: Character animation no longer flickers between walking and jogging when moving at a steady pace near a gait change.
- **Social**: Chat: holding TAB no longer cycles through interface buttons, and typing a message no longer triggers gameplay actions such as crouching or going prone.
- **Social**: Voice chat: muting your microphone actually stops transmitting, and your voice is no longer captured twice.
- **Social**: Voice chat: with several players around, every voice is heard, and a player who leaves stops being audible instead of lingering or being heard twice after rejoining.
- **Player**: Spawn: a "Spawning..." screen now holds until the world is ready, so you no longer see a daytime flash or the camera snapping straight right after spawning.

## [0.1.0-dev.202608092359] - 2026-08-09

### Added

- **Player**: Players now have an animated body: you see your own body in first person and other players are fully animated — walk/run/jump, crouch (C) and prone (W), in-place turn, sit/drive in vehicles, emotes (T wheel) and carrying. Carrying a box is only possible while standing, and holstered tools follow the body.

## [0.1.0-dev.202608022359] - 2026-08-02

### Added

- **Graphics**: The world is now lit and animated by the real star system: sunlight, day/night and
  sunrise/sunset colours follow the actual star, distant planets and moons are correctly lit
  even at astronomic range, the sky follows the star — in the main view AND in vehicle mirrors —
  and fades to space with altitude, and every body rotates on its axis at its real period. The
  HUD now also shows your longitude/latitude and the local time of the body you stand on. Adds
  free-flight and marker tools for inspecting the system.

## [0.1.0-dev.202607192359] - 2026-07-19

### Added

- **Graphics**: Added Graphics settings to toggle real-time shadows on/off and adjust the sun shadow draw distance (persisted, applied live).
- **Props**: New storage containers lock any crate that settles on their floor so it can't be knocked around — pick it back up to free it.
- **Audio**: Players have sound: footsteps (random samples, cadence following your speed), the torch switch and the jump. They are positional and replicated, so you hear the players around you walk, jump and light their torch.

### Changed

- **Server**: Update server URLs to the new infrastructure
- **Props**: Carried objects now feel much better: they don't snap to your hands on pickup — they ease in and trail as you move, react to bumps, and are solid immediately. Look down to set an object on the floor, or up to place it high.
- **Player**: The interaction reach is now a single configurable value on the player.
- **Props**: The dev spawn wheel is now server-authoritative: objects land in front of you, on the ground and upright, and the server decides where. The mouse wheel rotates a carried object by 15° notches, and holding the middle mouse button free-rotates it on all axes with the mouse — both about the object's centre.
- **Mining**: The mining depot is no longer spawnable and packs its ore into a hauling box.
- **Vehicles**: Vehicles steer and brake with the engine off, and the engine can be cut at any speed.
- **Interface**: In the settings menu, Esc now goes back instead of releasing the mouse.
- **PlanetTech**: Update planet tech. generate heightmap for each LOD, fix teleport to another planet / point.
- **Server**: On network, planets are now generic objects.

### Fixed

- **Social**: Fix text chat (connection to the server)
- **Performance**: Fixed a physics CPU spike on server start-up: props reloaded from persistence no longer all re-run collision at once — they reload frozen and wake up when a player approaches.
- **Props**: A carried object no longer shoves you around, and looking up inside a container no longer flings it onto the roof.
- **Player**: Using a 3D screen no longer strands your camera in space.
- **Vehicles**: A crate that falls or is thrown into a truck bed is now weighed like a hand-loaded one.
- **Props**: You can no longer grab an object or open a vehicle door through a building wall.
- **Vehicles**: Plus brighter truck headlights and a class of client crashes fixed.

## [0.1.0-dev.202607122359] - 2026-07-12

### Added

- **Audio**: Vehicles have sound: doors, engine start/stop, an engine note that rises with the revs, a horn (H) and a special horn (Alt+H), hand brake and head lights. The engine must now be started with the ignition key (I) while standing still before the vehicle will drive.
- **Interface**: Changing the screen resolution now asks you to confirm within 10 seconds and reverts automatically otherwise, so a too-large resolution can't lock you out.
- **Interface**: You can now show/hide the on-screen debug panels from Settings → General, or with a rebindable key (default Alt+²) available in the Controls menu.
- **Props**: Test containers now have collision.

### Changed

- **Vehicles**: Updated the mini truck model (fixing the wheel spin axis and the cargo-bay weight zone).
- **Props**: Carried objects now physically collide with the world: you can bump and rest them against the ground, walls and vehicles, and stack them by looking up or down to raise/lower a held object. An object dragged out of reach (e.g. stuck behind a wall) is dropped automatically.
- **Interface**: The dev spawn wheel (T) is now a two-level menu (category → variant);
- **Props**: The pallet crates it spawns can be picked up and carried.
- **Performance**: Update physics to 60 FPS.
  fix per-chunk collision bodies for Jolt at astronomic coordinates
  fix terrain data export + cache validation + idle physics sleep

### Fixed

- **Interface**: The pause menu no longer closes when you click in the void — use Esc or the Resume button.
- **Vehicles**: Truck: the steering wheel now turns the right way at a sensible speed, and the reverse camera is no longer mirrored.
- **Vehicles**: Fixed truck doors that could refuse to open once a prop was spawned nearby, and carrying crates from a normal distance held items now float a bit further ahead.

## [0.1.0-dev.202607052359] - 2026-07-05

### Added

- **PlanetTech**: Update planet tech, add valleys, texture...
- **Props**: Editor-only: add a DyingStar tool to import/export a scene's server props to horizonserver's startup_items.json.

### Changed

- **PlanetTech**: Update export options for planets
- **Vehicles**: Vehicle steering now feels progressive and self-centring, with a speed-sensitive steering lock (sharper at low speed, more stable at high speed).

### Fixed

- **PlanetTech**: Fix planet folder && build
  add Bardok house for test
  add Kankan containers for test
- **Props**: You can no longer interact with something you can't actually see: picking up an object now requires a clear line of sight to it, and a vehicle door only opens from the handle on your side (outside on foot, inside when seated) when it isn't blocked.
- **Player**: Players who join now see the current state of everyone already in the world (torch on/off, equipped tool, carrying…), instead of only seeing it after the next change.
- **Vehicles**: Vehicle fixes: an empty vehicle no longer drives off on its own (it coasts to a stop), vehicles spawn with the hand brake on, a door left open is now visible to players who join later, and the truck's steering wheel turns correctly around its column.

## [0.1.0-dev.202606282359] - 2026-06-28

### Added

- **Vehicles**: Vehicles can now use a real 3D model: working wheels and steering wheel, openable doors with look-at handles, Blender-authored collision, and in-cab screens. A door must be opened (look at its handle + E) before you can get in or out.
- **Buildings**: Habs test - container

### Fixed

- **Buildings**: Fixed wrong LOD settings for the VIP hab that caused a visual glitch. The correct model is now displayed when being close to it.

## [0.1.0-dev.202606212359] - 2026-06-21

### Added

- **Mining**: Feat: mining zones generate rock fields server-side on player entry (seeded, renewable)
  feat: small / medium / large mineable rock variants
  feat: per-zone mineral replicated via `mineral_id` (gold / iron / cryptonite)
- **Graphics**: Add a 30-minute day/night cycle and a physical sky (with sunrise/sunset colours) to the sandbox.
- **Graphics**: Feat: FPS limit + field-of-view graphics settings (persisted)
- **Audio**: Feat: working audio settings (bus volumes, input/output device, mic test)
- **Player**: You can now see other players turn their flashlight on and off.
- **Vehicles**: Improve cargo: drop an item in a truck's bed (or over the side) to load it, drive it around, and tip the truck to spill it. Changed render of  rear-view mirrors / reversing camera screens.
- **Interface**: New "Dev mode" toggle in the Video settings: it ignores the saved resolution/fullscreen on launch (handy when running several game windows at once).
- **Vehicles**: Toggle your flashlight while seated in a vehicle (driver or passenger).
- **Vehicles**: Stand in a truck bed to add your weight to its load, and load a crate by dropping it in the bed; carrying a crate no longer flips a truck.
- **Social**: Add an in-game text chat: shown by default on the left, F12 to hide/show, Enter to write and send, Escape to cancel, Tab to switch channel.
- **Props**: Add food ration props (biscuit, nutrigris).
- **Interface**: Start screen: a Quit button. The mouse cursor shows when opening the pause menu. The debug overlay stays in the corner at any resolution.
- **Vehicles**: Vehicles can show a live rear-view camera and side mirrors on in-cab screens (reusable RearCamera drop-in; "mirror" flips it left/right). The truck ships with a reversing camera + two mirrors.
- **Vehicles**: Vehicle head lights: a dev just drops Light3D(s) into the "vehicle_light" group of their vehicle scene (no code); the driver toggles them with L. Shown on the HUD and the in-cab dashboard.
- **Vehicles**: The bed spills its whole load when the vehicle tips over.

### Changed

- **Server**: Upgrade the project to Godot 4.7
  enable HDR
- **Interface**: Your video settings (monitor, resolution, fullscreen, v-sync) are now kept between sessions.
- **Mining**: Mining rock pieces now weigh according to their size, and carrying one into a truck bed adds its weight to the load.
- **Controls**: All gameplay keys (vehicle reset/lights, brake & hand brake, the "Zapette" cleanup tool, the spawn wheel) are rebindable in Settings → Controls.
- **Controls**: E embarks a vehicle; Y leaves it. one spawn wheel on T.
- **Interface**: Pause menu reordered (Resume / Settings / Return to menu / Quit); Settings opens the full menu.
- **Controls**: L is contextual: head lights while driving, the player's flashlight on foot. The flashlight is now visible to other players and starts off.

### Fixed

- **Mining**: Fix bug when player go out its appartment
  Fix rock can't carry
  Network optimisation
  Add engine brake on vehicule
  Enhance loading screen when join the universe
- **Mining**: Fix designer-placed mining depots being duplicated in the database on every server restart.
- **Interface**: Fix: settings menu active-category highlight + title; V-Sync label fix: main-menu and ERROR 1337 layouts no longer shift on window resize fix: pause menu button SFX
- **Player**: Other players' name tags no longer jitter, and are hidden when too far away.
- **Vehicles**: Spamming the vehicle reset key no longer makes the truck fly off.
- **Props**: You can no longer pick up items through walls; the carry prompt only shows when the item is actually reachable.
- **Interface**: The settings menu works: Controls list, Fullscreen/Windowed, Screen Resolution auto-filled from your monitor, Monitor selection.
- **Vehicles**: A parked truck no longer creeps with the hand brake on (it freezes once stopped).

## [0.1.0-dev.202606142359] - 2026-06-14

### Added

- **Vehicles**: You can now retrieve a crate or rock you placed in a vehicle's bed.
- **Props**: "[E] Carry" / "[E] Drop" prompts when aiming at a grabbable object or holding one.
- **Vehicles**: New truck parking hand brake: long-press Space under 3 km/h, released by throttle, stays engaged when you leave the truck. Shown on the dashboard, HUD and shortcut hint.
- **Mining**: Mining rocks can hold different minerals (gold added); the ore look is data-driven per mineral.
- **Vehicles**: Add a drivable networked truck (driver and passenger seats, powertrain, in-cab dashboard, free look); the admin cleanup tool can now remove vehicles and depot crates.
- **Props**: Add admin cleanup tool: ray from the player's hand, red/yellow aim line, click to delete the targeted prop (rock / box / depot only).
  Server-authoritative delete: frees the node (or forwards to Horizon) -> removed from GORC + database. World infrastructure is protected.
  Tools 1 (perforator) and 2 (cleanup) are now mutually exclusive.
  Mining depot placeholder spawns its networked copy on the game server (collision + collect/SEND logic), with a deterministic uuid (optional stable_id) to avoid duplicate accumulation; placed in Sandbox Capital.
- **Interface**: Press F6 to record the game screen (for bug reports or clips); recordings are saved as AVI files in your Documents/DyingStar/records folder.
- **Mining**: Add a mining depot: deposit mined ore, refine it by volume (ore purity, stock and per-crate fill shown on the depot screen) and extract a carryable crate of ore.
- **Mining**: Mining rocks now show their ore: a few small traces on the surface, while the real amount is revealed by breaking the rock — richer pieces contain more ore.

### Changed

- **Vehicles**: Seated players now count toward the vehicle's load (OVERLOADED).
- **Props**: Carried objects are solid to the world and other players (but not to the carrier).
- **Vehicles**: Seated players now add their weight (75 kg) to the truck's load and total weight;
- **Vehicles**: OVERLOADED accounts for passengers + bed cargo.
- **Interface**: The vehicle UI is now in English.
- **Performance**: Collision calculation reduction by 50 times (tested on 200 boxes and rocks)
- **Vehicles**: Smooth networked vehicles and players (client interpolation), and let the admin cleanup tool remove vehicles and depot crates.

### Fixed

- **Vehicles**: Cargo placed in a bed no longer disappears in multiplayer.
- **Vehicles**: A vehicle can no longer be loaded into another vehicle's bed.
- **Vehicles**: A vehicle seat is freed when its occupant disconnects.
- **Vehicles**: Smoother ride: no more camera jitter once seated, and the truck moves smoothly for everyone (driver included).
- **Vehicles**: "Driver seat taken" message when the driver seat is occupied; the enter-seat prompt no longer shows while already seated. You now exit beside the seat you used.
- **Vehicles**: Cargo no longer disappears when dropped into the bed in multiplayer.
- **Props**: Fix carried props (boxes, ore) despawning for other players over distance.
- **Props**: Fix the admin cleanup tool leaving ghost collisions after deleting a prop.
- **Mining**: Unify how player and prop properties replicate to nearby players, and fix mining rocks sometimes appearing at the world origin.

## [0.1.0-dev.202606072359] - 2026-06-07

### Added

- **Mining**: Press **E** to **pick up / drop** a mined ore (one at a time).
- **Mining**: Mining V0: equip a perforator, aim at a rock's predefined faults and drill to break it into pieces, visible and synchronized in multiplayer
- **Interface**: Add button in pause UI to return to menu (disconnect from the server)
- **PlanetTech**: Add planet data download for build and get locally for developers

### Changed

- **Mining**: Only a **fully mined** ore (no fault left) can be carried; you can't take one already carried by someone else.
- **Mining**: Carrying **slows you down**, the ore **floats in front of you** (no collision), and **everything is visible to other players**.
- **Mining**: The **perforator** is always present: **stowed** by default / while carrying, **out** when equipped.
- **Mining**: See https://github.com/DyingStar-game/DyingStar/pull/186
- **Server**: Enhance server error messages
- **Server**: Update to dotnet 9, remove login page (auth with JWT token)
- **Audio**: Remove Wwise, replaced by audio directly in Godot
- **Interface**: Review UI interface and settings: sound, livekit (vocal proximity)

### Removed

- **Player**: Also removes the F4 third-person camera, which conflicts with the aim-based mining

### Fixed

- **Player**: Fix pseudo on player and parent when changing parent (server and client fix)
- **Buildings**: Fix spawn in apartments
- **Server**: Fix crash on built game (wrong dotnet version)
- **Server**: Fix delete player on disconnect

## [0.1.0-dev.202605312359] - 2026-05-31

### Added

- **Buildings**: Manage apartments spawn

### Fixed

- **Graphics**: Fix light of the universe
- **Server**: Fix godot server (many errors)

## [0.1.0-dev.202605102359] - 2026-05-10

### Added

- **Server**: Add build game in GitHub Actions
- **PlanetTech**: Planet tech v1

### Changed

- **Server**: Install dotnet runtime in docker server
- **Server**: Rewrite code for player out of server zone
- **Server**: Update to Godot 4.6.1
- **Server**: Update docker for build server
- **Server**: New tree architecture

### Fixed

- **Server**: Fix log in /tmp (crash on Windows)
- **Server**: Fix SSH deploy
- **Server**: Fix build and deploy
- **Server**: Fix Wwise for dedicated server

## [0.0.1-test5] - 2025-12-16

- Version for the test5
