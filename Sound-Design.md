## Overview
- Source sound effects and design them with suitable tools to combat, UI, player actions, and ambience. 
- Create music that adapts to the player's surroundings.
- Ensure the audio syncs and avoids listener's fatigue.

### Tools
- FMOD Studio: A third-party software used as the primary sound-effects engine, intead of Unity's built-in engine.
- Sourced assets: SFX samples sourced from public-domain libraries (e.g. Freesound, Itch.io).
- FL Studio: Digital Audio Workstation used to create music.

### Examples of Sound

|   Category   | Sounds                          | Notes                              |
|--------------|------------------------------------------|-------------------------------------|
| **Ambience**     | wind, ruins, distant echoes     | loops subtly, creates mood that of an eerie dungeon          |
| **SFX**          | attack, jump, footsteps, ui, death   | spatialised, allowing player to identify direction of sounds  |
| **Music**        | low strings, glockenspiel and vibraphone         | adaptive to gameplay intensity      |


## Overview
This section goes over the implementation and approach towards creating an immersive soundscape for the player.

### Tasks
- Source sound effects and design them to fit combat, player interactions, and ambience
- Create music that adapts to the player's environment
- Ensure that the audio syncs correctly
- Implement strategies to avoid listener's fatigue

### Tools used
- FMOD Studio: A third-party audio engine used to handle all things sound in Unity.
- FL Studio: The Digital Audio Workstation behind all of the music created
- Sound samples: Sourced from the public domain, e.g. Itch.io and Freesound.org

### Different Types of Sound
|Category|Example sounds|Notes|
|--------|--------------|-----|
|**Ambience**|wind howling through ruins, distant echoes| loops subtly, creating eerie dungeon-like mood|
| **SFX**| attack, jump, footsteps, ui, death| spatialised, allowing player to identify direction of sounds|
| **Music**| low strings, glockenspiel and vibraphone | adaptive to gameplay intensity|

## Implementation
### Sound implementation examples
|Sound|FMOD Implementation|Adaptive audio techniques|
|----------|---------------|----------------|
|**Jump**|PlayOneShot()|Pitch randomisation|
|**Enemy footsteps**|PlayOneShot()|Randomising playing multiple different samples, pitch randomisation, spatialised|
|**Mage levitation**|FMOD EventInstance|Spatialised, looping|
|**Music**|Smooth transitions based on player parameters|Volume fade in/out through transition timelines|

### Adaptive audio techniques
- Pitch randomisation/Multiple sample randomisation: Applied on frequently triggered sounds to avoid listener's fatigue
- Parameter automation: Used to change FMOD EventInstances contextually based on given paremeters (e.g. calm music at spawn, intense music at boss room)

### FMOD Workflow
- Create events in FMOD Studio (e.g. `event:/Player/Combat/SwordHit`)
- Store references of events in FMODEvents.cs script in Unity using EventReference
- Initialise sound engine and play events using AudioManager.cs, using methods like PlayOneShot(reference, position), or CreateInstance(reference)
