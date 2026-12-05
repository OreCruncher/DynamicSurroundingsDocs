.. role:: underlined

biomes.json
===========

:asset:`Source reference <dsconfigs/biomes.json>`

This ``biomes.json`` file is where all the rules for biome effects are configured. The file is a Json array of zero or more configuration rules. Any number of rules can be created
based on what is needed.

The schema for a rule entry is as follows:

.. code-block:: JSON

    {
        "biomeSelector": "true",
        "_comment": null,
        "priority": 0,
        "clearTraits": false,
        "traits": [ "array", "of", "biome", "traits" ],
        "clearSounds": false,
        "resetFogColor": false,
        "fogColor": null,
        "fogDensity": null,
        "groundFog": null,
        "additionalSoundChance": null,
        "moodSoundChance": null,
        "acoustics": [ ],
        "actors": [ ]
    }

.. list-table:: Biome Configuration
    :widths: auto
    :align: center
    :header-rows: 1

    *   - Property
        - Value Type
        - Comment
    *   - biomeSelector
        - String
        - JavaScript which returns ``true`` to apply a rule to a biome, or ``false`` to not apply. Default is ``true``. See :doc:`../scripting/scripting`.
    *   - _comment
        - String
        - Single line comment to describe purpose of the rule. Default is ``null``, meaning no comment.
    *   - priority
        - Integer
        - The priority at which the rule will be applied. Default is ``0``. Lower priority rules are applied before higher priority rules, meaning higher priority rules can alter what a lower priority rule configured.
    *   - clearTraits
        - Boolean
        - Clears any existing traits before applying new traits. Default is ``false``. (*Added 1.21.1-0.4.3*; *deprecated 1.21.1-0.4.7*, see ``traits``)
    *   - traits
        - String array
        - Any array of 0 or more traits that are to be added to a biome. During configuration, Dynamic Surroundings will apply traits to all biomes before applying the ``biomeSelector`` script. See :doc:`../scripting/biometraits`. (*Deprecated 1.21.1-0.4.7*: use biome tag files instead, see :doc:`../packs/tagging`. Traits from a rule are only added after Dynamic Surroundings has guessed a biome's missing traits, so they can't replace a wrong guess, and a warning is logged for each file that uses them.)
    *   - clearSounds
        - Boolean
        - Clears any sound effects that have been configured by prior rules. Default is ``false``. The music Minecraft provides for the biome is added after every rule, so it is not cleared (see :doc:`../misc/music`).
    *   - resetFogColor
        - Boolean
        - Resets the Dynamic Surroundings fog coloration. Fog color will be the value defined by Minecraft or any other data pack that supplied fog color. Default is ``false``. (*Added 1.21.1-0.4.3*)
    *   - fogColor
        - String
        - Fog tint color, if any. Default is ``null`` meaning no setting. The format of the color string is RGB hex code (ex, "#FFD700" for gold). Please note the Minecraft default fog color is ``#C0D8FF`` which matches the blue sky color.
    *   - fogDensity
        - String
        - How thick the biome's fog is. Possible values are ``none``, ``light``, ``normal``, ``medium``, and ``heavy``. Default is ``null`` meaning no setting, which results in ``none``. Requires the *Biome fog* setting in :doc:`../config/modconfiguration` (:confval:`fogOptions.enableBiomeFog`).
    *   - groundFog
        - String
        - How thick the mist lying low over the ground is in the biome. Possible values are the same as ``fogDensity``. Default is ``null`` meaning no setting, which results in ``none`` (no ground fog). Ground fog also depends on the time of day, wind, and rain, and only forms in dimensions where it is enabled (see :doc:`dimensions`). Controlled by the *Ground fog* setting in :doc:`../config/modconfiguration` (:confval:`fogOptions.enableGroundFog`). (*Added 1.21.1-0.4.7*)
    *   - additionalSoundChance
        - Double
        - The chance that a sound of type ADDITION will play, checked every 4 ticks (5 times a second). Default is ``0.004``.
    *   - moodSoundChance
        - Double
        - The chance that a sound of type MOOD will play, checked every 4 ticks (5 times a second). Default is ``0.004``.
    *   - acoustics
        - Acoustic Array
        - A Json array of acoustic definitions for the biome. Default is ``null``. See :doc:`../concepts/acoustic`.
    *   - actors
        - Actor Array
        - The world actors the biome gives, such as dust devils. Default is none. See `World Actors`_ below. (*Added 26.3-5.2.0*)

As mentioned above, the chance related properties are actually scripts. These scripts have to evaluate to a double value in the range of 0.0 - 1.0. Each tick Dynamic Surroundings will generate a
random double value in the range of 0.0 - 1.0. If this value is less than or equal to the chance value, the effect will be applied.

Usually these scripts are simple constants (ex, "0.05"). However, since it is a script more complex logic can be applied to determine the chance value. For example, if you want to alter the
chance if a certain mod is loaded it could look something like:

.. code-block:: JSON

    "moodSoundChance": "platform.isModLoaded('theModId') ? 0.01 : 0.004"

This script increases the chance that a mood sound will play if the mod ``theModId`` is loaded. You can also create more complicated chance calculations based on game state, such as the phase of the
moon or player health.

During configuration, Dynamic Surroundings will combine all the biome configuration rules across all mods and resource packs where the biome selector evaluates to ``true``. There isn't any
specific best practice on how to approach the creation of rules. However, having rules that combine a lot of configuration changes may become unweildy, especially dealing with
exception cases.

Example Biome Selectors
-----------------------

.. code-block:: JSON

    "biomeSelector": "!MOUNTAIN && (WASTELAND && !SWAMP && !COLD)",
    "biomeSelector": "FOREST && !(DEAD || WASTELAND || SWAMP || SPOOKY) && lib.isBetween(biome.getTemperature(), 0.2, 1.0)",
    "biomeSelector": "lib.oneof(biome.getId(), 'minecraft:frozen_ocean', 'minecraft:deep_frozen_ocean')",
    "biomeSelector": "biome.getId() == 'minecraft:deep_frozen_ocean'"

Because these selectors are applied during configuration, the only function namespaces available are ``biome``, ``lib``, ``math``, and ``platform``. Note that this only applies to biome selectors - chance
calculations and acoustic filtering can utilize in-game state function namespaces.

*Since 26.3-5.2.0*, selectors can also use the constants and biome functions defined in ``scripts.json``, such as ``def.isHaunted()`` or
``def.isOpenLand() && !(SNOWY || JUNGLE || HOT || BEACH)``, and conditions and chances can use its constants and conditions functions, such as
``def.isFairDay()``. Dynamic Surroundings' own rules use them to keep repeated parts in one place. See :doc:`scripts`.

Two selectors name synthetic biomes rather than real ones: ``@player`` holds sounds that follow the player wherever they are, such as the stomach grumbling when
hungry and the heartbeat at low health, and ``@village`` holds the sounds of a village (roosters, anvils, dogs). Their sounds play in addition to those of the
biomes around the player, and their conditions decide when.

Example Biome Rules
-------------------

.. code-block:: JSON

    {
        "biomeSelector": "MOUNTAIN",
        "_comment": "Wind for Mountain",
        "acoustics": [
            {
                "factory": "biome.wind.mountains"
            }
        ]
    }

This is a fairly simple rule. It applies a wind background sound to any biome that has the trait ``MOUNTAIN``.

.. code-block:: JSON

    {
        "biomeSelector": "SWAMP && !FOREST",
        "_comment": "Basic Swamp Fog",
        "fogColor": "#406040",
        "fogDensity": "medium",
        "groundFog": "medium"
    }

This rule sets the fog color for biomes that have the trait SWAMP and are not FORESTs. When entering into such a biome the color will tint towards green, the fog will thicken, and mist
will lie over the ground.

.. code-block:: JSON

    {
        "biomeSelector": "END || biome.getName() == 'The Void'",
        "_comment": "It's The End!",
        "priority": 100,
        "clearSounds": true
    }

This rule clears any sounds that may have been assigned to The End biome or The Void. Since it is priority 100, it should be applied last.

.. code-block:: JSON

    {
        "biomeSelector": "TRUE",
        "resetFogColor": true
    }

This rule will clear any Dynamic Surroundings configured fog color for all biomes. The new value will be the color defined by Minecraft or any other data pack that defines the biome.
This setting is only available for versions 1.21.1-0.4.3+.

World Actors
------------

*Added 26.3-5.2.0*

A rule's ``actors`` list gives its biomes world actors (see `World Actors <../features.html#world-actors>`_). Each entry is:

.. code-block:: JSON

    {
        "actor": "dsurround:dust_devil",
        "conditions": "true",
        "chance": 0.03
    }

.. list-table:: Actor Entry
    :widths: auto
    :align: center
    :header-rows: 1

    *   - Property
        - Value Type
        - Comment
    *   - actor
        - ResourceLocation
        - Which kind: ``dsurround:dust_devil``, ``dsurround:waterspout``, ``dsurround:snowspout``, ``dsurround:firespout``, ``dsurround:wisp``, or
          ``dsurround:apparition``. One Dynamic Surroundings doesn't know is left out, with a warning in the log. Required.
    *   - conditions
        - String
        - A script saying when one can appear, such as ``weather.isNotRaining() && diurnal.isDay()``. Default is ``true``.
    *   - chance
        - Number or String
        - The chance, 0 to 1, of one starting in a stretch of the biome (128 blocks square) in a minute. A number, or a script giving one, for a chance that changes
          with the weather (``"weather.isRaining() ? 0.06 : 0.01"``). Default is ``0.03``. ``0`` takes away an actor an earlier rule gave.

A later rule's entry for the same actor replaces an earlier one's, so a modpack can change a chance, or remove an actor with a chance of ``0``.

Every player in a world sees the same actors, as where and when each starts comes from the world's seed and the time. The conditions are checked where the player
is, as a biome's sounds are: the weather and the time of day are the same for everyone, but a condition on the player's own state (their health, say) would have
players disagree about what is there, so keep conditions to the world. Each kind also has its own needs: a dust devil starts only on ground it can lift dust from,
a waterspout only on open water, a firespout only on open lava. Dimensions can turn them off with ``worldActors`` in ``dimensions.json`` (see :doc:`dimensions`).

.. code-block:: JSON

    {
        "biomeSelector": "def.isHaunted()",
        "_comment": "Apparitions wander dark forests and pale gardens at night (Scary Content), more often around Halloween (scripts.json)",
        "actors": [
            {
                "actor": "dsurround:apparition",
                "conditions": "diurnal.isNight()",
                "chance": "def.APPARITION_CHANCE * def.halloweenFactor()"
            }
        ]
    }

This is the rule Dynamic Surroundings uses for apparitions, with its pieces defined in ``scripts.json`` (see :doc:`scripts`). A later rule gives the spooky
Nether biomes (``def.isHaunted() && NETHER``, the soul sand valley) apparitions and soul-fire wisps of their own, with no ``conditions``: the Nether has no
night, so ``diurnal.isNight()`` is never true there, and a Nether rule that waits for it gives nothing.
