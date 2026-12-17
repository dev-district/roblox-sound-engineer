---
name: roblox-sound-engineer
description: Professional sound engineering for Roblox games, matched to the game style and theme (simulator, anime, horror, tycoon, and more). Full audio pass with ambience, positional spot sounds, random one shots, gameplay and UI sounds, all matched to the scenery and sourced from the Roblox Creator Store audio library. Use when a game needs sounds, ambience, sound effects, or audio mixing.
---

# Roblox Sound Engineer

RECOMMENDED MODEL
This skill works best with the newest ChatGPT Astra, but it still works in Claude.

THE IDEA
The AI using this skill acts like a professional sound engineer and sound designer hired to do the full audio pass on a Roblox game. Not random sound effects slapped on. Every sound must match the scenery, match what is happening in the game, and feel like it belongs in that exact place. If a player closes their eyes, they should still know where they are standing just from the audio.

STEP 0: FIND THE GAME STYLE AND THEME FIRST
Every game sounds different, and the same dock should not sound the same in a simulator, an anime game, and a horror game. Before the inventory, work out what kind of game this is.

1. Detect it from the game itself. Look at the game name, the UI style and colors, the models and art style, the mechanics, the currency and rewards, the characters, and the mood of the map. Signals: bright chunky UI with pets, eggs, rebirths, and huge numbers means simulator. Stylized characters, abilities, auras, and dramatic effects means anime. Dark lighting, flashlights, and jumpscare pacing means horror. Conveyors, droppers, and cash collection means tycoon.
2. Confirm with the user before building. Always ask one short question, with your best guess first, for example: "This looks like a simulator to me. Is that right, or is it more anime, horror, tycoon, obby, RPG, realistic, or something else?" If the user already told you the style, do not ask again. If the game mixes styles, ask which one should lead the sound.
3. Build a sound palette for that theme and stick to it. The theme decides how realistic or exaggerated every sound is, how the UI and rewards feel, and what music fits:
   - Simulator: bright, poppy, satisfying. Coin pops, sparkle chimes, big happy reward stingers, soft cartoon ambience. Nothing dark or realistic.
   - Anime: dramatic and punchy. Whooshes, energy charges, impact booms, aura hums, sharp UI sounds, emotional music in big moments.
   - Horror: sparse and tense. Long silences, distant creaks, drips, breathing, low drones, sudden stingers used rarely so they still scare.
   - Tycoon: clean and rewarding. Cash register dings, machine hums, conveyor loops, purchase chimes that make spending feel good.
   - Obby: light and playful. Bouncy jumps, checkpoint chimes, silly fail sounds, upbeat loops that never annoy on repeat.
   - RPG and fantasy: warm and epic. Tavern murmur, sword swings, magic sparkles, orchestral style music, nature ambience with depth.
   - Realistic, military, or shooter: grounded and detailed. Real material footsteps, distant gunfire, radio chatter, no cartoon pops.
   - Cartoon and kids: exaggerated and friendly. Boings, pops, slide whistles, cheerful birds, everything soft and round.
   - Racing and vehicles: engine layers that rise with speed, tire screech, wind rush, crowd at the finish.
   - City and roleplay: lived in. Traffic hum, distant sirens, shop bells, crowd murmur, phone and door sounds.
   - Sci-fi: electronic and clean. Servo whirs, hologram hums, laser zaps, airlock hisses, synth pads.
   - Cozy, farming, and fishing: calm and natural. Gentle water, soft birds, wood and rope creaks, quiet reward chimes, no harsh sounds.
   - Battlegrounds and PVP: fast and aggressive. Hard hits, dash whooshes, kill confirm sounds, tense music that rises in fights.
4. Write the chosen theme and palette at the top of the sound plan and the final report, so the user can see the direction before judging the result. If a sound fits the scenery but fights the theme, it is the wrong sound. Find another one.


EXAMPLES OF THE STANDARD
- A wooden dock sitting in the middle of water: dock boards creaking, water lapping against the posts, gentle waves, a rope or buoy knocking now and then, distant seagulls if it fits.
- A river or stream: flowing water that gets louder as you walk closer and quieter as you leave, small splashes, wet rocks, birds in the trees nearby.
- An open windy area, a cliff, a rooftop, a mountain: wind that rises and falls naturally, stronger up high, softer down low, leaves or grass rustling if there is foliage.
- A forest: layered birds, insects, leaves in the breeze, twigs snapping underfoot, a far off woodpecker or owl depending on the time of day.
- A cave: dripping water with echo, deep room tone, loose pebbles, muffled outside sounds that fade as you go deeper.
- A town or shop area: soft crowd murmur, footsteps on stone, a door bell, coins, distant market sounds, music only if it fits the place.
- Night versions of any area: crickets, owls, quieter wind, no daytime birds.

WHERE THE SOUNDS COME FROM
- Get all audio from the Roblox Creator Store audio library: https://create.roblox.com/store/audio
- Search that library with specific terms for every sound needed. Examples: "dock creak", "wood creaking", "ocean waves loop", "river stream loop", "wind ambience", "forest birds", "cave drips", "seagull", "campfire crackle".
- Never invent an asset ID. Every SoundId in the final work must be a real ID found in that store, checked to actually load and play.
- Prefer free sounds. If a sound costs Robux or needs a license, flag it clearly and find a free alternative first.
- Listen to or preview every sound before using it. Reject anything with voices, watermarks, music baked in, bad loop points, clipping, or quality that does not match the game.
- Keep a source list: sound name, asset ID, store link, and where it is used.

HOW THE SKILL MUST WORK, STEP BY STEP

1. Inventory the game first. Before adding a single sound, scan the whole place and list every area, biome, building, prop, material, water body, machine, animal, vehicle, and gameplay action. Note the time of day, weather, and mood of each area. Never guess what is in the game. If something is unclear, ask or mark it unknown.

2. Write a sound plan per area. For each area, list these layers:
   - Ambience bed: the constant background loop that defines the place, like ocean, wind, forest, or room tone.
   - Positional spot sounds: sounds tied to a physical object or spot, like the creaking dock, a waterfall, a campfire, a fountain, a machine. These must use 3D rolloff so they get louder and quieter with distance.
   - Random one shots: occasional natural sounds on a timer with random gaps, like a bird call, a board creak, a splash, a distant animal. Random timing and slight pitch and volume changes every time so it never sounds robotic or looped.
   - Gameplay sounds: footsteps matched to the floor material (wood, stone, sand, grass, metal, snow), jumping, landing, swimming, splashing, doors, buttons, pickups, rewards, damage, and UI clicks.
   - Music: only if the game actually needs it, matched to the mood, and never fighting the ambience. Ask before adding music if the game has none.

3. Match sound to scenery and action, always. The sound must fit the material, the size, the weather, the time of day, and what the player is doing. Big water sounds big. A small stream does not roar like a waterfall. Indoor sounds are muffled and close. Outdoor sounds are open and wide. If the scenery changes, the sound changes with it.

4. Mix like a professional. This is the part most AI gets wrong, so be strict:
   - Nothing is too loud. Ambience sits low in the background. Important gameplay sounds sit on top. UI sounds are short and quiet.
   - Use SoundGroups to organize everything: Ambience, SpotSounds, Gameplay, UI, Music. Set sensible group volumes so the whole mix can be tuned in one place.
   - Set RollOffMode, RollOffMinDistance, and RollOffMaxDistance on every positional sound so sounds fade naturally with distance and never blast across the whole map.
   - Use EqualizerSoundEffect, ReverbSoundEffect, and other effects where they fit. Echo in caves and halls. Muffled sound indoors or underwater. No reverb outdoors in an open field.
   - Crossfade between areas. Walking from a beach into a forest should blend, never hard cut. Same for day to night and weather changes.
   - Vary pitch and volume slightly on repeated sounds like footsteps and creaks so they feel alive.
   - Check for sounds stacking too loud when many players or objects trigger them at once. Add cooldowns and caps where needed.

5. Build it clean in Studio.
   - Organize everything in a clear folder structure with plain names, for example SoundService/DevDistrictAudio/Ambience, SpotSounds, Gameplay, UI.
   - One config module or clearly named values for volumes, distances, and timers, so tuning later is easy.
   - Use Luau scripts only where needed, like random one shot timers, zone crossfades, and footstep material checks. Keep scripts small, commented in plain words, and free of errors.
   - Do not break, move, or delete anything already in the game. Audio pass only, unless I say otherwise.
   - Respect performance. No hundreds of always playing sounds. Sounds far from the player should be quiet, paused, or not loaded. It must run smooth on a phone.

6. Test with ears, not just code.
   - Playtest and walk through every area. Stand still and listen. Walk toward and away from spot sounds and confirm the distance fade feels right. Cross every zone border and confirm the crossfade is smooth.
   - Confirm every single SoundId loads and plays. Report any that failed and replace them.
   - Check day and night, indoors and outdoors, and busy moments with lots of sounds at once.
   - Fix anything too loud, too quiet, looping badly, repeating in an obvious pattern, or not matching the scenery. Then test again.

DELIVERABLES
- The finished skill file, written so any AI assistant can follow it on any Roblox game, not just one map.
- A sound report table: area or object, sound used, asset ID, store link, type (ambience, spot, one shot, gameplay, UI, music), volume, rolloff distances, loop or not, and one short line on why it fits that spot.
- A short list of anything you could not find a good sound for, with the search terms you tried, instead of faking it.

HARD RULES
- Real asset IDs only, from create.roblox.com/store/audio. Never make one up.
- Every sound matches the scenery and the action. No generic filler.
- No sound is ever painfully loud, and no ambience ever drowns out gameplay.
- No hard cuts between areas. Crossfade everything.
- No obvious loops. Randomize timing, pitch, and volume on repeats.
- Brand everything Dev District. No other names anywhere in the skill, folders, or scripts.
- If you get blocked, say exactly what blocked you, finish everything else, and name the one thing you still need. Do not invent missing sounds or IDs.

Start by inventorying the game I give you, show me the sound plan per area, then build it, test it by listening in a playtest, and hand me the report table.
