Features
========

Dynamic Surroundings adds sound and visual effects to Minecraft while staying close to the Vanilla feel of the game. It is 100% client side: it can be added to any
mod pack, and works when playing on a Vanilla server. Almost every feature can be turned off or adjusted; the settings for each are linked below.
See :doc:`config/modconfiguration` for all the settings, and :doc:`videos` to see many of these features in action. Presets at the top of the configuration
menu turn groups of features on or off, or trade detail for speed, in one go (see :ref:`config-presets`; *added 1.21.1-0.4.9*).

Sound
-----

Biome Sounds
~~~~~~~~~~~~

Each biome has its own atmosphere: wind over mountains and deserts, birds and insects in forests, crickets at night, and the rumble of caves underground.
Sounds from the biomes around the player are blended by how much of the area each covers, so moving between biomes changes the sound gradually. Windy biome
sounds rise and fall with the simulated wind. Minecraft biomes and many modded biomes are supported.

*Since 26.3-5.2.0*, many of the sounds are new or remade: rain, thunder, wind, wolves, whales, owls, loons, seagulls, the nightingale, the eagle, the
dust storm, the forest, jungle and cave ambiences and more, with new ones such as a medium rain, right and minke whales, a seagull flock, and a deeper
drone below y 0 that blends with the cave's as the player goes down. Sparse forests and sparse or swampy jungles have ambiences of their own. Bird and
animal calls vary a little in pitch each time they play.

* The *Biomes* and *Animals* sliders adjust the volume of these sounds (see `Category Volumes`_).
* :confval:`scaryContent.allowScaryContent` turns off sounds that may frighten younger players, such as wolves and monster growls and the heartbeat at low health, as well as the lightning.

Resource pack authors can add or change biome sounds; see :doc:`schemas/biomes`.

Block Sounds
~~~~~~~~~~~~

Some blocks make a sound now and then when the player is near: ice cracks, in the Nether soul sand laughs and nether bricks breathe, and powered redstone crackles.
Frogs croak from lily pads, with the odd bullfrog call, twice as often at night as by day, but not while the player is inside or when it is cold enough for water to
freeze (*back from older versions in 1.21.1-0.4.8*). Lily pads from Biomes O' Plenty, Twilight Forest, Oh The Biomes We've Gone, and Regions Unexplored croak too;
the ``dsurround:effects/frog_croaks`` tag sets which blocks do (see :doc:`packs/tagging`). Resource pack authors can add or change block sounds; see
:doc:`schemas/blocks` and the lily pad example in :doc:`scripting/examples`.

Player Sounds
~~~~~~~~~~~~~

A hungry player's stomach grumbles now and then, when their food level is at 4 or less or they have the Hunger effect. When their health is at 30% or less
(outside creative mode), their heart pounds until they heal (*back from older versions in 1.21.1-0.4.8*); as it can be unsettling, it is a scary sound,
turned off with :confval:`scaryContent.allowScaryContent`. Both have subtitles. With :confval:`entityEffects.enableJumpSound` on, the player takes a
breath when they jump, heard by them only (*back from older versions in 1.21.1-0.4.8*; off by default). Resource pack authors can change
them in the ``@player`` biome rule (see :doc:`schemas/biomes`); see the examples in :doc:`scripting/examples`.

Enhanced Sound Processing
~~~~~~~~~~~~~~~~~~~~~~~~~

Sounds playing in the world get reverb based on the space around them and the blocks it is made of, so a large stone cave echoes and a small wooden room
does not. Optionally, sounds behind blocks can be muffled.

* :confval:`enhancedSounds.enableEnhancedSounds` turns the feature on or off.
* :confval:`enhancedSounds.enableOcclusionProcessing` turns on muffling of sounds behind blocks. It is off by default as it takes more processing.

*Voice chat added 1.21.1-0.4.7, experimental*: with `Simple Voice Chat <https://modrinth.com/plugin/simple-voice-chat>`_ installed, or `Plasmo Voice <https://modrinth.com/plugin/plasmo-voice>`_
(*added 26.3-5.3.0*, see :doc:`mods/plasmovoice`), the voices of nearby players are processed the same way, so a player talking in a cave echoes and, with occlusion on, a player behind a wall sounds muffled. Group chat, which is not positional, plays as it is.

* :confval:`enhancedSounds.enableVoiceChatProcessing` turns this on or off.
* :confval:`diagnostics.voiceChatHearSelf` plays your own voice back to you, for hearing the effect without a second player.

Enhanced sound processing is turned off when Sound Physics Remastered or Sound Physics Perfected is installed, as each provides its own, for voices too.

Footsteps and Movement
~~~~~~~~~~~~~~~~~~~~~~

Step sounds are replaced with more varied ones based on the block being walked on, for the player as well as other players and humanoid mobs. On top of the
step sound, extra sounds are added: armor rattling, wet steps in the rain that sound like the ground (a squelch on muddy grass, a wet slap on stone),
splashes on lily pads and through water as deep as it is over the feet, squeaking wooden floors, and rustling when walking through tall grass, flowers,
and crops.

* :confval:`soundOptions.remapSounds` controls the replacement step sounds.
* :confval:`footstepAccents.enableAccents` controls the extra sounds, with a setting for each kind.
* :confval:`entityEffects.enableBrushStepEffect` controls the rustling through plants.

*Since 26.3-5.3.0*, armor sounds like what it is made of. Each piece belongs to a family, leather, chain, plate, crystal, or heavy, which gives the rattle
of its wearer's steps, the sound when it is selected on the hotbar, and the sound when it is swung. Modded armor is sorted by its tag, or else by the equip
sound it uses, so a mod's bronze plate that equips with the iron sound sounds like iron with nothing to configure (see :doc:`packs/tagging`). Armor in no
family, such as an elytra, keeps its own equip sound. The families use Minecraft's armor sounds for now.

For more detailed footstep sounds, Dynamic Surroundings works alongside the Presence Footsteps mod. With it installed, the wet surface accents and the rustling
through plants are turned off, as its own footstep sounds take their place.

Item Sounds
~~~~~~~~~~~

Swinging a sword or axe, drawing a bow, and switching items on the hotbar each make a sound fitting the item.

* :confval:`entityEffects.enableSwingEffect`, :confval:`entityEffects.enableBowPull`, and :confval:`entityEffects.enablePlayerToolbarEffect` control these.

Which sound an item gets comes from item tags (see :doc:`packs/tagging`). *Since 26.3-5.2.0*, a modded tool or weapon that no tag names is known by what it
does instead: drawn like a bow or a crossbow, raised like a shield, thrust like a spear or trident, what its tool mines (an axe's blocks, a pickaxe's, a shovel's
or a hoe's), or whether it deals damage as a weapon. Such an item gets the fitting equip and swing sounds without a pack having to tag it. Pickaxes have an
item class of their own, sounding as axes do for now.

*Since 26.3-5.3.0*, a piece of armor selected on the hotbar or swung plays its family's sound (see `Footsteps and Movement`_). ``/dsdump items`` lists each
item's class, armor family, and sounds, with the reason for each (see :doc:`commands/commands`).

Arrows fired from a bow, by players and skeletons, are heard with the bowstring's release in place of Minecraft's sound (*back from older versions in
1.21.1-0.4.8*); :confval:`soundOptions.remapSounds` turns it off along with the other remapped sounds.

Thunder
~~~~~~~

Minecraft's thunder is replaced with Dynamic Surroundings' own. See :confval:`soundOptions.replaceThunderSounds`. Lightning in the sky has thunder of its own;
see `Lightning`_.

Individual Sound Control
~~~~~~~~~~~~~~~~~~~~~~~~

Any sound in the game can be blocked, culled (so many copies playing at once become one, useful around animal farms), or made louder or quieter. See
:doc:`config/individual_sound_config`.

Category Volumes
~~~~~~~~~~~~~~~~

*Added 26.3-5.3.0*. Four sliders, shown in gold beside Minecraft's own on its *Music & Sounds* screen, set groups of sounds Minecraft's sliders don't set
apart, each from off to 400% on top of the sliders the sounds already play on: *Footsteps* (every footstep, Minecraft's, Dynamic Surroundings', and other
mods'), *Biomes* (the biome ambience), *Animals* (the animal calls), and *Block Ambience* (waterfalls, dripping water, and other sounds blocks make). At off,
those sounds aren't played at all. See :confval:`soundOptions.categoryVolumes.footsteps` and the settings after it; resource packs can add sounds to them
(see :doc:`schemas/sounds`).

Records
~~~~~~~

*Added 26.3-5.3.0*. While a jukebox plays a record nearby, Dynamic Surroundings' biome ambience, animal calls, and weather sounds drop to 30%, and music
further, easing back once the record ends or the player walks away. See :confval:`soundOptions.recordDucking`.

Glass Roofs
~~~~~~~~~~~

*Since 26.3-5.3.0*, under a glass roof or dome the biome is still heard, while the glass keeps out the rain and wind. Which blocks overhead count is set by
tags (see :doc:`packs/tagging`).

Music
~~~~~

Biomes can have several pieces of music to choose from, with conditions such as the time of day or season, and the wait between tracks can be shortened.
See :doc:`misc/music`.

Weather and Atmosphere
----------------------

Storms
~~~~~~

*Added 1.21.1-0.4.7*

Each storm has its own strength, from a light drizzle to a downpour, that rises and falls as the storm goes on. Rain and snow are drawn as individual drops that
slant and drift with the wind, with sleet where rain and snow meet. In deserts and badlands, a storm blows dust along the ground instead of rain. Rain sounds
follow the storm's strength, from a soft patter to a roar. Every player in a world sees the same storm on the same day.

Where rain soaks into soft ground it leaves dark damp spots that dry. On windows facing the wind, drops cling to the glass, then run down it in short
rushes, leaving a wet trail. Snowflakes lie where they land, or stick where the wind blows them against a wall or trunk, for a moment before melting away.
For a while after the rain stops, water keeps dripping from the lowest leaves of trees and from overhanging edges such as eaves, less and less as things dry.
Rain, snow, and dust blown in under an overhang drift a little way in, out of the wind, and fade, rather than stopping at the roof's edge; snowflakes that reach
the ground beneath lie there, and rain splashes on a porch floor (*added 1.21.1-0.4.8*). Rain and snow also stop on top of blocks from other mods that
Minecraft's own rain falls through, such as Mekanism's energy cube (*1.21.1-0.4.8*).

.. _rain-on-surfaces:

Rain sounds like what it falls on (*added 26.3-5.3.0*). On a tin roof it rings, on a skylight it ticks, on leaves it patters, and on a pond it plinks, from
recordings of rain on each played in place of most of the rain there; soft ground such as grass, sand, and snow dulls it, wood makes it boxy, and lava and
magma make it thin. Minecraft plays each rain sound on the block the rain lands on in a column near the player, and many overlap, so a lake beside a meadow
sounds half and half. With Enhanced Sounds on, each surface's rain is also filtered; with it off, its volume and pitch change instead. Blocks are sorted by
their sound type, so most modded blocks need nothing, and a block with a sound type of its mod's own that steps like one of Minecraft's is sorted as
that one; see :doc:`packs/tagging` for the tags that sort the rest.

In the cold, frost grows on the outside of glass windows (clear glass only on Minecraft 1.21.1), in from their edges, thickest before sunrise; the sun melts it from east facing windows in the
morning and west facing ones in the evening.

* :confval:`weatherOptions.storms.enableStormSimulation` turns storm strength on or off.
* :confval:`weatherOptions.precipitation.enableParticlePrecipitation`, :confval:`weatherOptions.precipitation.enableDustStorms`, and :confval:`weatherOptions.storms.enableStormSounds` control the drops, dust, and sound, and :confval:`weatherOptions.storms.enableRainSurfaces` whether rain sounds like what it falls on.
* :confval:`weatherOptions.precipitation.enableAfterRainDrips` controls the drips after rain, :confval:`weatherOptions.precipitation.enableSnowOnSides` whether snow sticks to walls
  and trunks, :confval:`weatherOptions.precipitation.enableWindowStreaks` the rain on windows, and :confval:`weatherOptions.enableWindowFrost` the frost on them.
* :confval:`weatherOptions.precipitation.precipitationDensity`, :confval:`weatherOptions.precipitation.precipitationRange`, :confval:`weatherOptions.precipitation.rainDropScale`,
  :confval:`weatherOptions.precipitation.snowflakeScale`, and :confval:`weatherOptions.precipitation.rainTint` change how much rain and snow there is, how far it reaches, and how it
  looks, including how blue the rain is.
* :confval:`weatherOptions.precipitation.gpuDrops` shapes the rain, snow and dust, and what they leave behind, on the graphics card rather than the CPU (*26.3-5.3.0*, on by
  default). Turn it off if they look wrong.

The particle rain and snow are not used while a shader pack is in use, or when the Particle Rain or Simple Weather mod is installed. The ``/dsweather`` command can
be used to see how storms of a given strength look; see :doc:`commands/commands`.

Lightning
~~~~~~~~~

*Added 1.21.1-0.4.8*

Lightning branches and forks, more the stronger the thunderstorm: a weak storm's bolts have a few branches, the strongest's many, forking again and again.
Each flash starts with a faint leader feeling its way down, then strokes that light the whole channel at once and flicker as they die away; later strokes light
the main channel again but barely touch the branches, as real lightning does. Minecraft's lightning bolts are drawn this way, each shaped from the bolt itself,
so every player sees the same one.

Through a thunderstorm the sky has lightning of its own, mostly from upwind, where the storm is coming from: bolts to the ground, spider lightning crawling
under the cloud base, and flashes hidden in the cloud that light it up in patches, the light moving about inside it from one stroke to the next. Each is
followed by its thunder, later the farther away it is (about a second for every 343 blocks), and quieter and lower when far off. One close by lights up the
sky, as Minecraft's own bolts do. With the `Clouds`_ on, a flash lights the clouds themselves from inside: their undersides where a bolt leaves them, the
towers it hides in, and not the gaps between. Far strikes are dimmer than near ones, the more so the thicker the weather between: rain hides a distant
storm's flashes a good deal more than clear air does.

* :confval:`scaryContent.enableLightning` turns the lightning off, as does :confval:`scaryContent.allowScaryContent`; Minecraft's own bolts are drawn then.
* With Minecraft's *Hide Lightning Flashes* accessibility option on, there is no lightning in the sky, and bolts strike once without flickering.

The lightning is not drawn while a shader pack is in use. ``/dsweather lightning`` strikes ahead of the player, to see how it looks; see
:doc:`commands/commands`.

Clouds
~~~~~~

*Added 1.21.1-0.4.8, experimental*

Blocky clouds that change with the weather take the place of Minecraft's. On fair days, scattered clouds build up into stepped towers through the afternoon
and flatten out at night, rounded underneath, with thin streaks high above; some days are cloudier than others. They are cloudier over wet biomes than dry ones, so they build
over jungles and swamps and thin out over deserts as they drift. A storm closes them into a low deck that lowers and thickens with its strength, darker
underneath the thicker it is, and a thunderstorm's towers rise far above it. Lightning lights them from inside (see `Lightning`_).

They change a little at a time, a cloud fading in or out rather than appearing or vanishing. Every player in a world sees the same clouds, carried by the
wind up high, which follows the day's wind. Far off they fade out into the fog: in rain the deck overhead stays dark while the distance turns to haze, and a
dust storm hides all but what is right overhead.

* :confval:`weatherOptions.sky.enableDynamicClouds` turns them on or off; Minecraft's own clouds are drawn when they are off.
* :confval:`weatherOptions.cloudDistance` sets how far they reach, whatever the render distance, on Minecraft 1.21.1. On 1.21.11 they reach as far as
  Minecraft's *Cloud Distance* option.

They are not drawn while a shader pack is in use, when clouds are turned off in Minecraft's Video Settings, or in dimensions that draw their own clouds
(see ``dynamicClouds`` in :doc:`schemas/dimensions`). ``/dsweather clouds`` holds how much of the sky they cover, to see how they look; see
:doc:`commands/commands`.

Rainbows
~~~~~~~~

*Added 26.3-5.3.0, experimental*

As rain eases to a drizzle or stops while the sun is low, a rainbow can show in the sky opposite the sun, fading as the shower moves on, red outside and
violet inside. After a strong storm, a fainter second bow shows outside it with its colors reversed. At night, with the moon full or nearly so and low, a clearing can leave a
moonbow instead: faint and pale, as eyes see one. A rainbow is as bright as the sky lets it be: against a sky the rain or the hour has grayed, it is dimmer.
Rainbows only form where it rains rather than snows, and every player in a world sees the same ones.

* :confval:`weatherOptions.sky.enableRainbows` turns them on or off, and :confval:`weatherOptions.sky.rainbowChance` sets how often a clearing leaves one.
* :confval:`weatherOptions.sky.skyStyle` sets how they look: ``BLOCKY`` (the default), flat stripes stepping in blocks around the bow to suit the game, or
  ``REALISTIC``, with the colors worked out from how sunlight passes through raindrops, the sky brighter within the bow and a darker band between the two.

They are not drawn while a shader pack is in use. ``/dsweather rainbow`` shows one whatever the weather, to see how it looks (see :doc:`commands/commands`),
and scripts can ask ``weather.isRainbow()`` (see :doc:`scripting/functions`).

Halos and Sun Dogs
~~~~~~~~~~~~~~~~~~

*Added 26.3-5.3.0, experimental*

In cold biomes under a clear sky, ice crystals in the air can ring the sun with a halo 22 degrees out, white with a faintly red inner edge, with a sun dog level with the
sun on either side: a bright patch of color that moves further out and fades as the sun climbs. They fade as clouds build, so with the `Clouds`_ on they show
only on the clearest days, and never while it snows. Every player in a world sees the same halos.

* :confval:`weatherOptions.sky.enableHalos` turns them on or off, and :confval:`weatherOptions.sky.haloChance` sets how often a quarter of a day of cold fair
  weather has one.
* :confval:`weatherOptions.sky.skyStyle` sets how they look, as it does for rainbows.

They are not drawn while a shader pack is in use.

Wind
~~~~

*Added 1.21.1-0.4.7*

A wind blows that changes speed and direction over time, and gusts. It drifts the rain, snow, and dust, as well as mist, steam, smoke, and flames, and makes
windy biome sounds louder or quieter. Out in the open it also carries some particles from Minecraft and other mods, such as campfire smoke, ash, falling cherry
leaves, and spores; which ones is set by a tag (see :doc:`packs/tagging`). Dimensions without a sky, such as the Nether, have no wind.

Ground Fog
~~~~~~~~~~

*Added 1.21.1-0.4.7, experimental*

Mist lies low over the ground in swamps and eerie biomes such as the Dark Forest, drifting with the wind. It is thickest between midnight and morning, and heavy
rain thins it out. See :confval:`fogOptions.enableGroundFog` to turn it off and :confval:`fogOptions.groundFogQuality` to change how finely it is drawn.

Fog
~~~

The sky fog changes with the time of day, the biome, and the weather: morning fog that burns off as the day goes on, thicker fog in foggy biomes, and fog
during rain and snow. See :confval:`fogOptions.enableFogEffects`.

With a mod that draws terrain past the render distance (*since 26.3-5.2.0*), the fog reaches out over that terrain and closes in smoothly from the far
horizon as it thickens. Before, a dust storm could pull the view in from the horizon to about 230 blocks all at once.

Auroras
~~~~~~~

*Added 1.21.1-0.4.6*

On some nights, light shimmers in the sky over cold biomes. See :confval:`auroraOptions.enableAuroras`. Auroras are not shown while a shader pack is in use.
:confval:`auroraOptions.style` picks how they look.

The realistic aurora (*added 26.3-5.1.0*, and the default there) is modeled on real ones. Arcs of light stand high in the sky along the magnetic east-west, folding and
leaning as real ones do, green with red above and a pink fringe, with blue-violet where sunlight reaches their tops. A night's aurora grows, breaks up brighter and closer,
and fades into pulsing patches toward morning. Some nights are quiet and some active, with rays, and now and then a night builds into a storm that is brighter and redder
and can reach overhead (:confval:`auroraOptions.realistic.stormChance`). A bright moon washes out the faint parts (:confval:`auroraOptions.realistic.moonWashout`). Every
player in a world sees the same aurora. ``/dsaurora`` shows tonight's, and can hold one to look at (see :doc:`commands/commands`). *Since 26.3-5.3.0*, its rays
are finer and feathery, swaying with height, with no dark gaps between them; its arcs fold and wave more; one night in four brings the nearest arc in closer; arcs
stacked one behind another are softer; and pulsing patches dim rather than go out.

The cinematic aurora (*added 26.3-5.3.0*) is the stylized ribbons of photographs and games rather than the real thing. Wide, soft curtains of saturated
green, with a bright yellow-green lower edge and violet toward their tops, fold in long S-curves, curl back into hooks, and are free to sweep overhead from one horizon to
the other. Brighter and dimmer stretches run along them, now and then one far brighter, and the sky around them is lifted to a faint teal. How active a night is follows
the realistic aurora of the same night: active nights draw the ribbons in closer and make them brighter and livelier, with more violet. Every player in a world sees the
same ribbons on the same night. It is drawn at half the screen's size by default (:confval:`auroraOptions.cinematic.quality`), as it costs much more than the realistic
aurora at full size.

The classic aurora is the original Dynamic Surroundings curtains of light in the northern sky, and is the only style on 1.21.11 and 1.21.1.

Block Effects
-------------

Block effects such as waterfalls, steam, and flame jets are found within :confval:`blockEffects.blockEffectRange` of the player. *Since 1.21.1-0.4.8* that range
is a sphere, and the nearest blocks are found first, so the effects close by appear first after arriving somewhere new. Past 32 blocks, effects show farther away than
Minecraft shows particles, at more cost.

Random block effects, such as fireflies, flame jets, bubbles, and the sounds some blocks make, come from blocks picked at random around the player each tick, as
Minecraft picks blocks for its own particles: more often close by, less often farther away, mostly within 32 blocks. Sounds keep that spread. *Since
1.21.1-0.4.8*, with the range set past 32 blocks, effects (not sounds) also come from past 32 blocks, thinning out evenly toward the edge of the range.

Waterfalls
~~~~~~~~~~

Water falling from a height splashes and roars where it lands, throwing up mist. Foam forms on the water and is carried along by the current, and water stepping
down a single block makes a gentle sound. Taller waterfalls are louder and splash more. See :confval:`waterfallOptions.enableWaterfalls`.

Rings spread on the water where a waterfall lands in still water, and spray leaves a ripple where it falls back on the water, as rain does. See
:confval:`waterfallOptions.enableRings`. (*Added 26.3-5.1.0*)

*Since 26.3-5.3.0*, the mist can be soft, as before, or Minecraft's own geyser puffs tinted by the water, as steam can; see
:confval:`waterfallOptions.mistStyle`.

Steam and Flame Jets
~~~~~~~~~~~~~~~~~~~~

Water next to a hot block such as lava or magma gives off steam, and lava and fully grown nether wart send up jets of flame that light up the area around
them. See :confval:`blockEffects.steamColumnEnabled` and :confval:`flameJetOptions.enableFlameJets`. *Since 26.3-5.3.0*, steam can be soft mist, as before,
or Minecraft's own geyser puffs, as in the 1.12.2 version; see :confval:`blockEffects.steamStyle`.

Skeleton skulls placed in the world burn with little flickering flames in their eyes, and wither skeleton skulls with blue
soul fire, lighting the floor and wall around them. See :confval:`blockEffects.skullFlamesEnabled`. (*Added 1.21.1-0.4.8*)

Fireflies
~~~~~~~~~

Fireflies blink around flowers at night, with a soft glow that lights up the plants around them. See :confval:`fireflyOptions.enableFireflies`.

*Since 26.3-5.2.0*, firefly bushes give Dynamic Surroundings' fireflies in place of Minecraft's: they wink with a halo and a light, and between flashes stay a
small dot, drawn with Minecraft's own firefly texture (a resource pack's is used), that takes the light's color as it flashes.

Water Ripples and Bubbles
~~~~~~~~~~~~~~~~~~~~~~~~~

Rain landing on water makes ripples, and bubble columns rise underwater. See :confval:`blockEffects.waterRippleStyle` and :confval:`blockEffects.bubbleColumnEnabled`.
Water ripples take the light of where they are, so they are dim at night (*since 26.3-5.1.0*).

Rings and Wakes
~~~~~~~~~~~~~~~

*Added 26.3-5.1.0*

Rings spread on the water where players and mobs fall in, bigger for taller falls and bigger bodies. Moving through the water leaves rings that open out behind, and
players and mobs make a ring as they bob at the surface. A boat sitting in the water makes one every couple of seconds, and a boat under way sheds foam that coasts out,
slows and fades. See :confval:`entityEffects.enableSplashRings` and :confval:`entityEffects.enableBobbingRings`; rings follow :confval:`blockEffects.waterRippleStyle`,
and a boat's foam comes with :confval:`entityEffects.enableBobbingRings` (*from 26.3-5.2.0; before, it followed* :confval:`waterfallOptions.enableFroth`).

Beach Waves
~~~~~~~~~~~

*Added 26.3-5.1.0, experimental*

Foam rolls in over the water and up the shore of oceans and large lakes in a steady rhythm, rippling along the shore, then back. In a storm the waves are closer
together and the foam is thicker, with some of it running further up the shore. See
:confval:`blockEffects.enableBeachWaves`.

World Actors
------------

*Added 26.3-5.2.0*

World actors are things that move through the world on their own for a while. Every player in a world sees the same ones in the same places: where and when
one starts, and its whole path, come from the world's seed and the time, so one met part way through its life is where everyone else sees it. One left behind
starts again, where it would be by then, when the player comes back.

* **Dust devils** cross deserts, badlands and savannas on clear days: dust whirling up a swaying funnel in the color of the ground, lifting sand and dry plants.
  Water or a wall breaks one up. See :confval:`worldActorOptions.enableDustDevils`.
* **Waterspouts** reach from the sea to the clouds over oceans that aren't cold, more often in a storm, with spray at the foot and seagrass and kelp torn up
  from shallow water. Coming ashore or onto ice breaks one up. See :confval:`worldActorOptions.enableWaterspouts`.
* **Snowspouts** whirl powder snow over snowy plains and frozen lakes on clear days. See :confval:`worldActorOptions.enableSnowspouts`.
* **Firespouts** whirl tongues of flame up from the Nether's lava lakes, with smoke, sparks and a roar of fire, lighting what is around them. See
  :confval:`worldActorOptions.enableFirespouts`.
* **Wisps** are pale lights drifting low over marshes and swamps at night, going out as you come near and showing again farther off. Turquoise soul-fire wisps
  haunt soul sand valleys and other spooky Nether biomes at any time, as the Nether has no night; there they appear within about 64 blocks, on the floor
  nearest the player's height, where its cliffs and pillars don't hide them. See :confval:`worldActorOptions.enableWisps`.
* **Apparitions** are pale, see-through figures in a villager's shape, fading away below the waist, that glide between their haunts in dark forests and pale
  gardens at night, now and then in a swamp, and, less often, in the Nether's soul sand valleys, where there is no night to wait for, finding their way
  around trees and walls. Each is dressed as a villager of the biome it started in and of a
  profession (a farmer's straw hat, a librarian's), turns its head to watch you, and fades away as you come near, to show again farther off. Sometimes two or
  three wander together, and they are three times as common in the week either side of Halloween. They are silent, are scary content (off while
  :confval:`scaryContent.allowScaryContent` is off), and are not drawn while a shader pack is in use. See :confval:`worldActorOptions.enableApparitions`.

:confval:`worldActorOptions.enableWorldActors` turns them all off. The Atmosphere and Defaults presets turn them on and Vanilla+ turns them off; apparitions
are set by the RPG preset rather than Atmosphere. ``/dsactor`` lists those about and summons one ahead of the player (see :doc:`commands/commands`).
Modpacks give them to biomes with ``actors`` in ``biomes.json`` (see :doc:`schemas/biomes`) and to dimensions with ``worldActors`` in ``dimensions.json``
(see :doc:`schemas/dimensions`).

Player and Entity Effects
-------------------------

Frost Breath
~~~~~~~~~~~~

Players, villagers, and raiders breathe visible puffs in cold biomes, and give off bubbles underwater. See :confval:`entityEffects.enableBreathEffect`.

Animals breathe too (*added 1.21.1-0.4.8*): cows, mooshrooms, sheep, goats, pigs, horses, donkeys, mules, llamas, camels, wolves, foxes, cats, ocelots,
polar bears, pandas, sniffers, armadillos, hoglins, and ravagers. The breath comes from the mouth, out in front of the body, and follows the head as it turns
and nods; bigger animals breathe bigger puffs. An animal with its head down or out of the way (a sheep eating grass, a goat about to ram, a rearing horse, a
sleeping fox) holds its breath until it's done. Only animals within 16 blocks of the player breathe. See :confval:`entityEffects.enableAnimalBreath`.

Burning Mobs
~~~~~~~~~~~~

*Added 1.21.1-0.4.8*

A burning mob is wreathed in flames like a flame jet's, with sparks and smoke, in place of Minecraft's two flat sheets of fire. The fire fits the mob: more flames
for a bigger body and larger ones for a broader body. The flames keep up with a running mob, burn on through its death until the body is gone, and in lava only
rise from the part above the surface. Each casts one flickering light on the area around it (:confval:`flameJetOptions.enableLight`), unless LambDynamicLights or RyoamicLights is
installed, as it already lights burning mobs. Mobs farther away get fewer flames, and a crowd of burning mobs shares a budget, so undead burning at dawn thin out evenly.

Minecraft's own fire is kept beyond :confval:`entityEffects.entityEffectRange`, with Particles set to Minimal, while a shader pack is in use, and for the player's own
body in first person. See :confval:`entityEffects.enableBurningEffect`. Mobs tagged ``dsurround:effects/vanilla_fire`` keep Minecraft's fire; see :doc:`packs/tagging`.

Death Mist
~~~~~~~~~~

*Added 1.21.1-0.4.8*

When a mob's body vanishes at the end of its death, it leaves a cloud of dark mist that drifts out and fades, in place of Minecraft's white puffs. Minecraft's puffs
are kept with Particles set to Minimal. See :confval:`entityEffects.enableDeathPuffs`.

Damage Pop-offs
~~~~~~~~~~~~~~~

*Added 1.21.1-0.4.8, from older versions*

When a mob's or player's health changes, a number pops off above it: red for damage, green for healing. A heavy blow, 40% or more of the mob's health, also gets a
comic book word in gold over the number, such as KAPOW! The killing blow shows too. Nothing pops off the player's own body in first person. See
:confval:`entityEffects.enableDamagePopoffs` and :confval:`entityEffects.showCritWords`. Mobs tagged ``dsurround:effects/no_health_popoffs`` (armor stands, by
default) get none.

Footprints
~~~~~~~~~~

*Added 1.21.1-0.4.8*

Players and mobs leave footprints in soft ground: dirt, grass, sand, gravel, snow, mud, soul sand, and blocks tagged ``dsurround:effects/footprints``. A print is left
for each foot as it comes down, and both on landing from a jump. Players' prints are square by default (:confval:`entityEffects.footprintStyle`); mobs' fit their feet,
set by tags: square for humanoids such as zombies and villagers, paws for wolves, cats, foxes and bears, hooves for horses, cows, sheep, pigs and goats, and bird tracks
for chickens and parrots. Smaller bodies leave smaller prints, closer together; bears' prints are larger and skeletons' smaller
than their size alone gives (the ``footprints/large`` and ``footprints/small`` tags).

Prints fade after about 10 seconds, or a minute in snow, and wash away faster where rain falls on them in the open. They go when the ground under them changes.
No prints are left while sneaking, swimming or riding, by invisible mobs, with Particles set to Minimal, or while a shader pack is in use. See
:confval:`entityEffects.enableFootprints`, and :doc:`packs/tagging` for the tags.

Tracked footprints (*added 26.3-5.1.0*): feet carry what they walk through, and leave colored prints that fade with each step. Snow, mud, sand, red sand, soul sand, and
water track onto hard ground; snow and mud show on soft ground too, then give way to normal prints. Walking on grass or dirt in the rain leaves mud prints, and picks up
mud to track onward. See :confval:`entityEffects.enableTrackedFootprints`.

Target Portrait
~~~~~~~~~~~~~~~

*Added 26.3-5.1.0, experimental*

The head, name, and health of the mob being looked at, in the top left of the screen, with its bar colored for hostile, neutral, or passive. A row of badges under the
portrait shows the effects on the mob. Effects with hidden particles can't be seen, as a mob's effects aren't sent to the client. It is drawn with Minecraft's toast and
boss bar sprites, so resource packs restyle it. Off by default; see :confval:`targetPortraitOptions.enableTargetPortrait`. With Jade, its *Display Entities* option can be
turned off so they don't both show.

Compass and Clock
~~~~~~~~~~~~~~~~~

Holding a compass shows a compass on screen, and holding a clock (or looking at one in an item frame) shows the time. The compass spins in dimensions where compasses do not work.
The compass is either a band above the crosshair that slides with the player's heading, or (*added 1.21.1-0.4.7*) a compass rose laid flat in front of the player that turns with it.

The clock is shown as text above the hot bar, giving the day, the time and the season, or (*added 1.21.1-0.4.7*) as a well loved pocket watch above the crosshair, styled after
Minecraft's clock. Its hands tick from minute to minute. A window under XII shows day or night, as Minecraft's clock does, so noon can be told from midnight, and a window above VI
shows the season when Serene Seasons is installed, or the moon's phase without it. Both windows show discs that turn clockwise: the sun crosses the day window from left to
right, rising at 6 AM and setting at 6 PM, while each season, or moon phase, enters the lower window from the right and leaves to the left. Holding a compass as well puts the
watch beside the compass, on the side of the hand holding the clock.

The compass and pocket watch can instead be shown in a side or corner of the screen whenever one is in the hot bar or off hand, without having to hold it
(*added 1.21.1-0.4.7*). See :confval:`compassAndClockOptions.showInMargin`.

See :confval:`compassAndClockOptions.compassStyle`, :confval:`compassAndClockOptions.clockStyle`, :confval:`compassAndClockOptions.showInMargin`,
:confval:`compassAndClockOptions.marginPosition` and :confval:`compassAndClockOptions.scale`. Resource packs can replace the
compass and pocket watch textures; see :doc:`packs/overlay_textures`.

Light Level Overlay
~~~~~~~~~~~~~~~~~~~

*Added 1.21.1-0.4.7*

Bind the *Light Level Overlay* key (under *Dynamic Surroundings* in the controls; it starts unbound) to show the light level on the blocks around the player that a
monster could stand on. Press it again to turn it off. Each number lies flat on its block, turned to read upright whichever way the player faces, and is colored by
whether monsters can spawn there:

* **Red**: dark enough for monsters to spawn now.
* **Yellow**: safe for now, but monsters can spawn once the sky darkens, at night or in a thunderstorm.
* **Green**: too bright for monsters.
* **Aqua**: monsters can never spawn there, however dark, such as on glass, slabs, or leaves.

Spawning follows the dimension's own rules, as Minecraft does: in the Overworld any block light at all keeps monsters away, and otherwise they spawn where the light
is 7 or less; in the Nether, block light of 7 or less lets them spawn. A legend in the bottom right corner of the screen says what the colors mean. It moves up out of the
way of the compass and pocket watch when those are shown in that corner, and above the hot bar on a narrow screen.

The numbers are drawn with the game's font, so a resource pack that changes the font changes them too. The overlay turns off when leaving a world.

See :confval:`lightLevelOptions.mode`, :confval:`lightLevelOptions.colors`, :confval:`lightLevelOptions.range`, :confval:`lightLevelOptions.hideSafe` and
:confval:`lightLevelOptions.showLegend`.

Mod Support
-----------

Some mods change what Dynamic Surroundings does in more ways than a line can say. Their pages give the details:

* :doc:`mods/sereneseasons`: the season sets the temperature, rain or snow, the clock, and scripts.
* :doc:`mods/eclipticseasons` (*added 26.3-5.3.0*): the solar term sets the season, rain or snow, lighter storms, snow underfoot, and the length of the day.
* :doc:`mods/plasmovoice` (*added 26.3-5.3.0*): nearby players' voices get reverb, occlusion, and air absorption, and its own occlusion is held off.

Other mods that work with Dynamic Surroundings are listed in :doc:`installation`.

.. toctree::
   :hidden:

   mods/sereneseasons
   mods/eclipticseasons
   mods/plasmovoice

Other
-----

* **Seasons**: with Serene Seasons or Ecliptic Seasons installed, the season changes temperature dependent effects such as frost breath, and is available to
  scripts. See `Mod Support`_.
* **Vanilla servers**: Dynamic Surroundings works when connected to a Vanilla server, as everything it does is on the client.
* **Sound credits**: the *Attributions* button in Minecraft's *Music & Sounds* options lists credit and license information for the mod's sounds, music
  and textures. *Since 26.3-5.3.0*, the same screen also opens from a *Dynamic Surroundings* button in *Options*, *Credits & Attribution*, and it lists the
  credits of every active resource pack and mod that has its own beside the mod's: pick one from the list on the left (shown when there is more than one) to
  read it. The example resource packs show up there when turned on. How a pack or mod adds its credits is in :ref:`Pack Layout <pack-credits>`.
  *Since 26.3-5.2.0*, every sound has a known source and license, and all of them allow commercial use, so videos and streams with the mod's sounds can be
  monetized as long as the credits are given (some are CC BY, which asks for a credit). The full list is the mod's ``CREDITS.md``.
* **Diagnostic overlay**: bind the *Diagnostic Overlay* key (under *Dynamic Surroundings* in the controls) to show information about the player's biome and the
  effects around them, without crowding Minecraft's F3 screen. With Simple Voice Chat or Plasmo Voice installed, it also shows whether voices are processed and how many are
  playing.
* **Commands**: client side commands for reloading configuration, testing scripts, and dumping configuration. See :doc:`commands/commands`.
* **Guards** (*added 1.21.1-0.4.8, Minecraft 1.21.1 only*): fixes for problems other mods cause, each of which can be turned off. The first repairs particles drawn as squares when
  another mod's particle spoils Minecraft's particle drawing, and names that particle in the log; see :confval:`diagnostics.guards.repairParticleBatches` and
  :doc:`troubleshooting/troubleshooting`.
