## Script events

Here is a list of all available events in the editor. Unless noted otherwise, these are placed in the root control of a script.

## Events category

**OnEvent**: General type event. Any other event can somehow be derived from it, though it is simpler to just use those instead. If **RemoveTransition** is set to True, the event will only trigger once.

**OnIdleGoHome**: A useful event which allows NPC to return to its home point after it is finished engaging enemy or otherwise doing some job. X and Y specify its home point, Direction specifies its direction on start and upon reaching its home. 

**OnDeadPlayerGoHome**: An event which makes an NPC return to its home point upon main character's death. If **KeepFollowing** is set to True, the NPC will follow the main character upon its respawn.

**OnIdleEvent**: An event which triggers when the NPC this script refers to is not doing anything and when Conditions are met.

**OnPlatformOneTimeEvent**: An event which can only trigger once per map. Note that the event will reactivate if the player leaves and re-enters the map.

**OnOneTimeEvent**: An event which can only trigger once per game.

**OnToggleEvent**: Is initially in "Off" state. If OnConditions evaluate to True, the event will trigger, perform OnActions, and become "On". Similarly, if the event is in "On" state and OffConditions evaluate to True, the event will trigger, perform OffActions, and become "Off". If **ResetOnPlatformLoad** is set to True, the toggle will reset to "Off" state on every map re-entry.

**OnDeath**: Triggers upon every player death.

**OnDelayCommand**: An event which triggers **Seconds** after all Conditions are met. It will trigger at most **ReRuns** times.

**OnIdleTorchJob**: A variant of OnIdleWalkPath, see below

**OnIdleWalkPath**: An event which forces NPC to start walking the path if Conditions are met and it is idle. If **Loop** is greater than 0, the NPC will keep walking the path upon reaching its end. Upon reaching the end of the path, EndAction are performed if EndConditions evaluate to True. SetEffect and StopEffect can be used to create/stop an effect upon reaching a waypoint.

**NOTE**: You must specify the path first using AddGotoLocation, and after OnIdleWalkPath you must use ClearGotoLocations.

**OnPortalEvent**: Triggers when a gate opens. If no Conditions are given, it will open when a player unit comes close. Can't be used in SCRIPT_PLATFORM type script!

**OnPlayerReviveOrPlatformEnter**: An event which triggers when main character revives on this platform, or when it re-enters the platform. Only used in SCRIPT_PLATFORM type script!

**OnPlayerDeathOrPlatformChange**: An event which triggers when main character dies or othervise leaves this platform. Only used in SCRIPT_PLATFORM type script!

**OnQuestItemLost/Remove/Found**: Events triggered when an item is lost/taken away/found in the inventory.  Only used in SCRIPT_PLATFORM type script!

**OnAttackPattern**:

**OnFollowMe/Toggle/Forever**:

## RTSSpawnSystems category

**InitSpawn/RtsSpawnNT**: Allow setting a spawn using the parameters. Used only in SCRIPT_RTSSPAWN type script!

## Cinematics category

**CreateCutScene**: Generates a cutscene from supplied data. Only used in SCRIPT_CUTSCENE type script!

tbd...