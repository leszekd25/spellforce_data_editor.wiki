## Script types

There are currently 9 types of scripts. As of 29.11.2018 these are effectively divided into 2 groups: State scripts, and General scripts. In future, script typing might be enforced in one way or another.

**SCRIPT_CAMERA** a general type script which should contain camera-only elements. Currently no functionality implemented...

**SCRIPT_AI:** a general type script which should contain description of AI behavior. It must be named "Ai", and there must be only one SCRIPT_AI type script per platform.

**SCRIPT_RTSSPAWN:** a general type script which should contain description of RTS spawns for a given platform. It must be named ClanRtsSpawnXXX, where XXX is platform name, and there can only be one SCRIPT_RTSSPAWN type script per platform.

**SCRIPT_EFFECT:** a general type script which should contain description of campfires on the map. It must be named EffectsXXX, where XXX is platform name, and there can only be one SCRIPT_EFFECT type script per platform. Currently no functionality implemented...

**SCRIPT_PLATFORM:** a State type script which should coontain platform- and player-related game state elements. It must be named n0, and there can only be one SCRIPT_PLATFORM type script per platform.

**SCRIPT_NPC:** a State type script which should contain npc-related game state elements.It must be named nXXX, where XXX is the npc ID. **NOTE:** SCRIPT_NPC type scripts have unique access to dialog edit mode via the script info panel.

**SCRIPT_PATCH:** a State type script which should contain fixes to existing scripts. It must be named Patch, and there can only be one SCRIPT_PATCH type script per platform. Virtually useless...

**SCRIPT_CUTSCENE:** a general type script which should contain description of a cutscene.

**SCRIPT_CUSTOM:** a general type script which can contain anything.