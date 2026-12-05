.. role:: underlined

Commands
========

/dsmm <command>
---------------

Alters the behavior of the Music Manager.

.. list-table:: Music Manager Subcommands
    :widths: auto
    :align: center
    :header-rows: 1

    *   - Command
        - Comment
    *   - reset
        - Resets the Minecraft Music manager. Causes the current music to terminate, and changes the internal timers so that another music selection will be made in the very near future.
    *   - pause
        - Pauses the music manager, stopping any current music and will block further playing until it is unpaused or reset. (*Added 1.21.1-0.4.1*)
    *   - unpause
        - Allows the music manager to play music. (*Added 1.21.1-0.4.1*)
    *   - whatsplaying
        - Reports which sound is being played by the Music Manager. (*Added 1.21.1-0.4.2*)

/dsreload
---------

Causes Dynamic Surroundings to clear internal caches and rescan registries, mod assets, resource packs, and disk configuration locations. Useful when developing resource packs where changes are made and
need to be hot loaded without exiting the Minecraft client. Can also be used if a desync is suspected.

/dsscript <script>
------------------

Executes an arbitrary script and displays the result. For example, ``/dsscript Math.sqrt(9) * 6`` should respond with ``18.0``. Useful for performing calculations on the side as well as testing.

/dsbiome <biome ID> <script>
----------------------------

Executes an arbitrary script entry using the specified biome configured in the execution environment. Useful for testing :term:`biome selector <Biome Selector>` script fragments. For example, ``/dsbiome minecraft:plains OVERWORLD && PLAINS``
should return ``true``.

/dsweather <subcommand>
-----------------------

Shows and overrides the simulated storm strength, wind, ground fog, window frost, clouds, and rainbows, and strikes lightning. Intended for testing and for seeing how weather of a given strength looks; it only changes
what the client sees and hears, and does not affect game mechanics. Overrides stay in place until cleared or the player disconnects. Running ``/dsweather`` with no
subcommand reports the current storm: its strength band, its strength as a percent of full strength, and the game's own rain level. (*Added 1.21.1-0.4.7*)

.. list-table:: Weather Subcommands
    :widths: auto
    :align: center
    :header-rows: 1

    *   - Subcommand
        - Comment
    *   - strength \<0-100>
        - Holds storms at the given percent of full strength. If it is not raining, the strength takes effect once it rains (for example, after ``/weather rain``).
          Everything that follows the storm follows it, beach waves and mud footprints included (*since 26.3-5.2.0*).
    *   - clear
        - Removes the storm strength override so storms are simulated again.
    *   - wind
        - Reports the wind's speed, as a percent of a full storm's wind, and the direction it is blowing toward.
    *   - wind speed \<0-300>
        - Holds the wind at the given percent of a full storm's wind. Values over 100 match the stronger winds of thunderstorms and dust storms.
    *   - wind direction \<0-359 | compass point>
        - Holds the direction the wind blows toward, given as degrees clockwise from north or as one of the compass points ``N``, ``NE``, ``E``, ``SE``, ``S``, ``SW``, ``W``, ``NW``.
    *   - wind clear
        - Removes the wind speed and direction overrides so the wind is simulated again.
    *   - groundfog
        - Reports whether ground fog thickness is overridden or comes from the biomes.
    *   - groundfog \<0-100>
        - Sets ground fog to the given thickness everywhere, as a percent of the thickest.
    *   - groundfog clear
        - Removes the ground fog override so each biome's own ground fog is used again.
    *   - frost
        - Reports whether window frost is overridden or follows the weather.
    *   - frost \<0-100>
        - Gives every window the given amount of frost, as a percent of the most, at once and whatever the weather or temperature.
    *   - frost clear
        - Removes the frost override so window frost follows the weather again; it then grows or melts toward what the weather calls for.
    *   - clouds
        - Reports what the dynamic clouds are like now: how much of the sky they cover, how thick the thinnest and thickest are, how far their base has lowered,
          and whether that is the weather's or held by this command. Says so instead if the dynamic clouds are not drawn. (*Added 1.21.1-0.4.8*)
    *   - clouds \<0-100> \[thickness]
        - Holds how much of the sky the dynamic clouds cover, as a percent, and optionally how thick the thickest are, in blocks (1 to 120), at once. The rest
          still follows the weather: the storm still lowers and darkens them. (*Added 1.21.1-0.4.8*)
    *   - clouds clear
        - Removes the clouds override so the clouds follow the weather again, easing back over a minute or so. (*Added 1.21.1-0.4.8*)
    *   - lightning \[ground | spider | sheet]
        - Strikes lightning ahead of the player, whatever the weather: a bolt to the ground (the default), spider lightning crawling under the cloud base, or a
          flash hidden in the cloud. Says so instead if the lightning is turned off (see :confval:`scaryContent.enableLightning`). (*Added 1.21.1-0.4.8*)
    *   - rainbow
        - Reports whether rainbows follow the weather or one is shown by this command. (*Added 26.3-5.3.0*)
    *   - rainbow \<0-100> \[primary]
        - Shows a rainbow at the given strength, as a percent, whatever the weather, opposite the sun while it is low (or a moonbow opposite a low moon). With
          ``primary``, without its second bow. Nothing shows with :confval:`weatherOptions.sky.enableRainbows` off. (*Added 26.3-5.3.0*)
    *   - rainbow clear
        - Lets the weather decide on rainbows again. (*Added 26.3-5.3.0*)

/dsconfig preset [name]
-----------------------

With no name, lists the configuration presets in chat; click one to put the command for it in the chat box. With a name, applies that preset and saves the configuration,
as its button in the configuration menu does, but without the confirmation screen. Works without Cloth-Config installed. See :ref:`config-presets` for what each preset
does. (*Added 1.21.1-0.4.9*)

/dsconflicts
------------

Lists in chat the Dynamic Surroundings features that are turned off in this session because another mod is installed, and which mod each one stands aside for;
for example, particle rain and snow when Particle Rain is installed. If nothing is turned off, it says so. The same list is written to the log at startup and shown
in the diagnostic overlay. See :ref:`mods-that-replace-a-feature` for the mods involved. (*Added 1.21.1-0.4.7*)

While a shader pack is in use, it also lists the effects the shader pack keeps off, of those switched on in the configuration: auroras, ground fog, dynamic
clouds, particle weather, window frost, the lights from fireflies, flame jets and burning mobs, soft particle edges, flames on burning mobs, footprints,
apparitions, and (*since 26.3-5.3.0*) rainbows and halos. See `Shader Packs <../installation.html#shader-packs>`_. (*Since 26.3-5.2.0*)

/dsactor [kind] [seed]
----------------------

With no kind, lists how many of each kind of world actor are about. With a kind (``dust_devil``, ``waterspout``, ``snowspout``, ``firespout``, ``wisp``,
``apparition``), starts one about 16 blocks ahead of the player, whatever the biome, weather and time, for seeing how it looks. A waterspout needs open water
there and a firespout open lava; it says so if there is none, or if world actors or that kind are turned off in the configuration or in this dimension.
Apparitions are capped at three at a time, so one summoned past that takes the place of one there is. See `World Actors <../features.html#world-actors>`_.
(*Added 26.3-5.2.0*)

*Since 26.3-5.3.0*, a seed after the kind summons the same actor every time: the same shape, path, and life, for comparing how one looks. Without a seed, one
is picked at random and the reply names it, so a good one can be summoned again.

/dsprofile [scene] [seconds]
----------------------------

Records a performance profile of the game with Java Flight Recorder, to attach to an issue when something seems slow. With no scene, it records two minutes of the
game as it is; a scene shows one effect at its heaviest while it records, and the number of seconds (10 to 600) sets the length. The recording is saved zipped in
``config/dsurround/profiles``, without personal information. When it is done, a *[Copy summary]* button in chat copies a short summary of the recording to
paste where a file can't be attached. See :doc:`../troubleshooting/jfr` for how to use it, the scenes, and what is in a recording. (*Added 1.21.1-0.4.7;
summary added 1.21.1-0.4.8*)

.. list-table:: Profile Scenes
    :widths: auto
    :align: center
    :header-rows: 1

    *   - Scene
        - Comment
    *   - general
        - The game as it is; nothing is changed. The default.
    *   - ground_fog
        - Ground fog at its thickest, everywhere. In single player it also clears the weather.
    *   - weather
        - A thunderstorm at full strength. In single player it also starts the thunderstorm.
    *   - frost
        - The most frost on every window.
    *   - clouds
        - The dynamic clouds in a thunderstorm at full strength, half the sky covered with tall clouds. In single player it also starts the thunderstorm.
          (*Added 1.21.1-0.4.8*)
    *   - aurora
        - A storm of the realistic aurora at its height, overhead. (*Added 26.3-5.1.0*)

/dsaurora [subcommand]
----------------------

Shows tonight's realistic aurora in chat: how active it is, how far through its night, its colors, and how far away its arcs are. With the cinematic aurora
(*26.3-5.3.0*), how active it is, how far through its night, and how many ribbons it has and how they are laid out. The subcommands hold one look until
``/dsaurora clear`` or disconnecting, to check it. They do nothing with :confval:`auroraOptions.style` set to ``CLASSIC``. (*Added 26.3-5.1.0*)

.. list-table:: Aurora Subcommands
    :widths: auto
    :align: center
    :header-rows: 1

    *   - Subcommand
        - Comment
    *   - activity quiet|moderate|active|storm
        - Holds how active the aurora is. It shows tonight whatever :confval:`auroraOptions.chance` says, at night, in a cold biome.
    *   - phase growth|breakup|expansion|recovery
        - Holds the aurora at that point in its night.
    *   - colour normal|red|pink|crimson
        - Holds the realistic aurora's colors. The cinematic aurora's colors are always its own.
    *   - clear
        - Lets the aurora follow its night again.

/dsdump <subcommand>
--------------------

Dumps out cached information to the ``minecraftinstance/config/dsurround/dumps`` folder. Useful when creating a resource pack and the final cached result needs to be analyzed.

.. list-table:: Dump Subcommands
    :widths: auto
    :align: center
    :header-rows: 1

    *   - Subcommand
        - Comment
    *   - biomes
        - Lists all biomes and associated configuration information, with where each biome trait came from, and ends with the biomes whose traits were guessed, to
          check (*added 1.21.1-0.4.7*). See :doc:`../scripting/biometraits`.
    *   - sounds
        - A list of all :term:`sound events <Sound Event>` known by Dynamic Surroundings, both registered in the sound event registry as well as defined with mods and resource packs.
    *   - dimensions
        - All cached dimension information defined for Dynamic Surroundings.
    *   - blocks
        - List of all blocks, tags, and blockstates. ``nostates`` can be specified to not emit blockstate information. *Since 26.3-5.3.0* it also gives each
          block's sound type and what rain sounds like on it, with what decided that: a ``rain_on_*`` or ``rain_absorbing`` tag, its sound type, or neither
          (hard ground, as stone). A metal block that rain sounds like stone on needs ``dsurround:effects/rain_on_metal``.
    *   - blocksbytag
        - List all blocks, organized by tag.
    *   - blockconfigrules
        - Lists cached block config rules.
    *   - blockstates
        - Dumps all possible block states.
    *   - items \[namespace]
        - A dump of the item registry and the tags associated with each item. *Since 26.3-5.3.0* it also gives each item's class, armor family, and sounds,
          with the reason for each (a tag, what the item does, its equip sound, or a fallback), under a summary that counts items by class and family and lists
          the modded items needing a look: armor in no family, armor with no equip sound, tools with no class, or a class tag the item's behavior disagrees with. With a namespace, it
          dumps only that mod's items, to ``items-<namespace>.txt``.
    *   - tags
        - Lists all Dynamic Surroundings tags along with their members.
    *   - entities
        - Lists the entity types and the Dynamic Surroundings effects (frost breath, item swing, and so on) each one gets.
    *   - diregistrations
        - Dumps all component registrations in the dependency container; only makes sense to me. :)

/dsversion
----------

Checks whether a newer version of Dynamic Surroundings is available and reports the result in chat, with links to the download and other information. The
check runs in the background, so the result arrives a moment after the command. This works even if the version check when joining a world has been turned off with
:confval:`generalOptions.enableModUpdateChatMessage`. (*Added 1.21.1-0.4.6*)
