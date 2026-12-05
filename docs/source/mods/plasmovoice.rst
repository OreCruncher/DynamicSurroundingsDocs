Plasmo Voice
============

`Plasmo Voice <https://modrinth.com/plugin/plasmo-voice>`_ is a proximity voice chat. With it installed, the voices of nearby players get the same reverb,
occlusion, and air absorption as other sounds, as with Simple Voice Chat (*added 26.3-5.3.0*): a player talking in a cave echoes, and with occlusion on, a
player behind a wall sounds muffled.

* **Turning it on or off**: :confval:`enhancedSounds.enableVoiceChatProcessing`, the same setting as for Simple Voice Chat. It has no effect unless
  :confval:`enhancedSounds.enableEnhancedSounds` is on.
* **What is processed**: voices that come from a place in the world. Voices Plasmo Voice plays without a position play as they are.
* **Plasmo Voice's own occlusion**: its *Sound occlusion* option lowers the volume of voices behind blocks. While Dynamic Surroundings processes voices, that
  option is held off and greyed out, so a voice isn't muffled twice. Your setting isn't changed: it is back as you left it when processing is off.
* **Hearing it alone**: :confval:`diagnostics.voiceChatHearSelf` plays your own voice back to you, from your head, while Plasmo Voice is sending it in
  proximity chat. Use headphones. The playback comes a moment after you speak, so the end of a word can sound repeated ("Hello lo"),
  most noticeably in the open; Plasmo Voice's own microphone test does the same. A second player nearby is the clearer test.
* **Diagnostics**: the diagnostic overlay shows whether voices are processed and how many are playing, under "Plasmo Voice".
* **Sound Physics Remastered**: with it installed, Dynamic Surroundings' enhanced sound processing is off, for voices too. Plasmo Voice's own
  `Sound Physics addon <https://modrinth.com/mod/pv-addon-soundphysics>`_ does the same for its voices with Sound Physics Remastered.

Plasmo Voice is needed on the server too (or in a singleplayer world, where it starts its own).
