sounds.json
===========

:asset:`Source reference <sounds.json>`

Dynamic Surroundings extends Minecraft sound definitions with additional fields. These fields are used to render atribution and license information
in the **Individual Sound Configuration** configuration menu.

This is an example from Dynamic Surroundings ``sounds.json`` file:

.. code-block:: JSON

	"biome.wind": {
		"subtitle": "dsurround.sound.caption.wind",
		"ds_credits": [
			{
				"name": "Wind blowing into some cactus spine, on the top of the mountain, in the desert of Atacama (Chile).",
				"author": "felix.blume",
				"website": "https://www.freesound.org/people/felix.blume",
				"license": "Creative Commons 0"
			}
		],
		"sounds": [
			{
				"name": "dsurround:ambient/outside/wind",
				"stream": true
			}
		]
	}

The extended information can be found in the ``ds_credits`` property. The property is an array of entries where each entry could correspond to an individual ogg file
that make up the :term:`sound event <Sound Event>`. This is what it looks like when rendered in the Minecraft client:

.. image:: images/soundconfig.png

*Any* ``sounds.json`` file can be augmented with the ``ds_credits`` property data. Dynamic Surroundings will scan all mods and resource packs looking for this augmented
information so that it can be rendered in the display. Minecraft will ignore this property information.

Sounds defined in ``sounds.json`` do not have to be registered as sound events with Minecraft. Dynamic Surroundings will read the content of the file and initialize it's
own internal caches. This allows resource pack authors to add new sounds to the client (rather than replace) without the need of support code.

Volume Categories
-----------------

*Since 26.3-5.3.0*, a sound can be put in one of Dynamic Surroundings' volume categories (see :confval:`soundOptions.categoryVolumes.footsteps` and the
settings after it) with ``ds_volume_category``, so its slider sets it too:

.. code-block:: JSON

	"ambient.marsh": {
		"ds_volume_category": "biomes",
		"sounds": [ "mypack:ambient/marsh" ]
	}

The values are ``footsteps``, ``biomes``, ``animals``, and ``block_ambience``. Block step sounds, mob step sounds, and footstep accents are in ``footsteps``
already. Every sound Dynamic Surroundings plays from its biome and block configuration has a category of its own.

The older ``ds_category`` property is no longer read (*since 26.3-5.3.0*). The sound settings screen shows each sound in the category it plays in: that of
the sound factory that plays it, or one guessed from its name. Files that still have the property load as before.
