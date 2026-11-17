.. role:: underlined

scripts.json
============

:asset:`Source reference <dsconfigs/scripts.json>`

*Added 26.3-5.2.0*

Constants and functions for scripts, so a value or a piece of a script used in many rules is written once and has a name. A rule then uses
``def.APPARITION_CHANCE`` or ``def.isFairDay()`` in place of the number or the expression. Dynamic Surroundings' own rules in ``biomes.json`` use them, and a
modpack can add its own, or redefine Dynamic Surroundings', with a ``scripts.json`` placed as the other configuration files are (see
:doc:`../packs/layout`): in a resource pack or mod as ``assets/<namespace>/dsconfigs/scripts.json``, or on disk as
``config/dsurround/configs/<namespace>/scripts.json``.

The file is an object with up to three sections:

.. code-block:: JSON

    {
        "constants": {
            "APPARITION_CHANCE": 0.1,
            "HALLOWEEN_FACTOR": 3
        },
        "biome": {
            "isHaunted": "SPOOKY && !UNDERGROUND"
        },
        "conditions": {
            "isHalloween": "platform.isCurrentDateInRangeOf(10, 31, 7)",
            "halloweenFactor": "def.isHalloween() ? def.HALLOWEEN_FACTOR : 1"
        }
    }

.. list-table:: Sections
    :widths: auto
    :align: center
    :header-rows: 1

    *   - Section
        - Holds
        - Used by
    *   - constants
        - Named values: ``true`` or ``false``, a number, or a string.
        - Every script, as ``def.NAME``.
    *   - biome
        - Functions for biome rules: expressions of the biome traits (``SPOOKY``) and the ``biome``, ``lib``, ``math``, and ``platform`` namespaces.
        - Biome selectors, as ``def.name()``.
    *   - conditions
        - Functions for every other script: expressions of the game as it is played, such as ``diurnal.isNight()`` or ``weather.isRaining()``.
        - Conditions and chances (acoustics, actors, sound factories and the like), as ``def.name()``.

Names are written without ``def.``: a letter or underscore, then letters, digits, and underscores. Like every name in a script, they are not case
sensitive, so ``def.chance`` and ``def.CHANCE`` are the same name. Keys starting with an underscore are comments and are skipped, as ``_comment`` is
elsewhere.

Functions
---------

A function takes no arguments and is an expression worked out each time it is used, so ``def.isFairDay()`` follows the weather and the time of day as the
expression it names would. A function may use the constants, everything its kind of script can use, and the other functions of its own section:
``halloweenFactor`` above uses ``isHalloween``. A function of nothing but constants and fixed values is worked out once, when the scripts using it are compiled.

The two sections are kept apart because biome selectors run during configuration, when nothing of the game being played is known. A biome function that
used ``diurnal.isNight()``, or a conditions function that used ``SPOOKY``, couldn't work, so it is refused when the file loads, with a message in the log
naming it and the file it is in. So are a function that uses a name that isn't defined (a typo, say), and functions that use one another in a loop
(``a`` using ``b`` using ``a``). What such a function leaves out goes with it: every function that uses it is left out too, and named in the log. The rest load.

Replacing a Definition
----------------------

Every ``scripts.json`` is read when resources load, Dynamic Surroundings' own first. A later file's definition of a name replaces the earlier one, whichever
section either was in, and the log says which file replaced which. Since every rule using the name follows its definition, a modpack can change something
Dynamic Surroundings does throughout by redefining one name. For example, this makes apparitions twice as common, and Halloween last two weeks either side:

.. code-block:: JSON

    {
        "constants": {
            "APPARITION_CHANCE": 0.2
        },
        "conditions": {
            "isHalloween": "platform.isCurrentDateInRangeOf(10, 31, 14)"
        }
    }

Nothing built into Dynamic Surroundings can be replaced this way: every definition is named under ``def.``, which none of the built-in namespaces use.

Dynamic Surroundings' Definitions
---------------------------------

These are the definitions Dynamic Surroundings ships and uses in its own ``biomes.json``.

.. list-table:: Constants
    :widths: auto
    :align: center
    :header-rows: 1

    *   - Name
        - Value
        - Used for
    *   - ``def.APPARITION_CHANCE``
        - ``0.1``
        - The chance of an apparition in dark forests and pale gardens at night.
    *   - ``def.SWAMP_APPARITION_CHANCE``
        - ``0.015``
        - The chance of one in a swamp at night.
    *   - ``def.NETHER_APPARITION_CHANCE``
        - ``0.02``
        - The chance of one in a soul sand valley, or another spooky Nether biome. The Nether has no night, so it holds all the time.
    *   - ``def.NETHER_WISP_CHANCE``
        - ``0.1``
        - The chance of soul-fire wisps in a soul sand valley, or another spooky Nether biome.
    *   - ``def.HALLOWEEN_FACTOR``
        - ``3``
        - How many times as common apparitions are around Halloween.

.. list-table:: Biome Functions
    :widths: auto
    :align: center
    :header-rows: 1

    *   - Name
        - Expression
    *   - ``def.isShallowOcean()``
        - ``OCEAN || SHALLOW_OCEAN`` (deep oceans are ``DEEP_OCEAN`` alone)
    *   - ``def.isAnyOcean()``
        - ``def.isShallowOcean() || DEEP_OCEAN``
    *   - ``def.isFrozenOcean()``
        - ``lib.oneof(biome.getId(), 'minecraft:frozen_ocean', 'minecraft:deep_frozen_ocean')``
    *   - ``def.isOtherDimension()``
        - ``NETHER || END``
    *   - ``def.isOpenLand()``
        - ``!(UNDERGROUND || def.isShallowOcean() || RIVER || def.isOtherDimension())``: the Overworld's surface away from water
    *   - ``def.isTemperate()``
        - ``lib.isBetween(biome.getTemperature(), 0.2, 1.0)``
    *   - ``def.isWooded()``
        - ``FOREST || CONIFEROUS || DECIDUOUS``
    *   - ``def.isArid()``
        - ``DESERT || BADLANDS``
    *   - ``def.isFrozen()``
        - ``COLD && ICY``
    *   - ``def.isHaunted()``
        - ``SPOOKY && !UNDERGROUND``

.. list-table:: Conditions Functions
    :widths: auto
    :align: center
    :header-rows: 1

    *   - Name
        - Expression
    *   - ``def.isFairDay()``
        - ``weather.isNotRaining() && diurnal.isDay()``
    *   - ``def.isFairNight()``
        - ``weather.isNotRaining() && diurnal.isNight()``
    *   - ``def.isFairDaylight()``
        - ``weather.isNotRaining() && !diurnal.isNight()``: the day with its sunrise and sunset, for what sings at dawn and dusk
    *   - ``def.isMild()``
        - ``weather.isNotRaining() && !weather.canWaterFreeze()``: fair, and warm enough that water doesn't freeze (insects, frogs)
    *   - ``def.isMildDay()``
        - ``def.isMild() && diurnal.isDay()``
    *   - ``def.isMildNight()``
        - ``def.isMild() && diurnal.isNight()``
    *   - ``def.isScaryNight()``
        - ``diurnal.isNight() && global.allowScary()``
    *   - ``def.isOutInVillage()``
        - ``state.isInVillage() && !state.isInside()``
    *   - ``def.isHalloween()``
        - ``platform.isCurrentDateInRangeOf(10, 31, 7)``: the week either side of October 31, by the player's own date
    *   - ``def.halloweenFactor()``
        - ``def.isHalloween() ? def.HALLOWEEN_FACTOR : 1``

``/dsscript`` (see :doc:`../commands/commands`) evaluates a script with the constants and conditions functions, so ``/dsscript def.isFairDay()`` shows
what it gives now, and ``/dsbiome <biome ID> <script>`` with the constants and biome functions, so ``/dsbiome minecraft:dark_forest def.isHaunted()`` shows
whether a biome is one.
