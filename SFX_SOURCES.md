# Watchpost weapon SFX sources

All clips are **real recordings**. No AI / ElevenLabs / text-to-sound.

## License

- **Sonniss GDC Game Audio Bundle** — royalty-free for use in commercial media; no attribution required; may not be resold as a standalone SFX library; may not be used to train AI/ML models.
- **Freesound CC0** for `scar_A` (and unused footstep clips in the DREADING audition set).

Processed to 44.1 kHz stereo MP3 192 kbps, short fades, peak near −2 dBTP for guns / booms.

## Banks already processed in DREADING audition (`/workspace/dreading-audio/audition`)

| Clip | Source | Notes |
|---|---|---|
| m4_A | Sonniss 2015_p1 · Coll Anderson · EFX EXT M4 Shots 02 B | first exterior shot group |
| m4_B | Sonniss 2016_p2 · Assault Rifle - M4 - 03 - Burst 03 | short burst |
| m4_C | Sonniss 2016_p1 · Audiobeast HK416 5.56 5 m single | AR/M4 family |
| ak47_A | Sonniss 2016_p3 · AKM 7.62×39 1 m triple | |
| ak47_B | Sonniss 2018_p5 · AK-47 outdoor 2 m behind gun | |
| scar_A | Freesound CC0 · augustsandberg 231245 (FN SCAR-H range) | first shot |
| m249_burst_A/B | Sonniss 2016_p3 · HK MG4 5.56 LMG bursts | same role as M249 |
| m249_burst_C | Sonniss 2016_p4 · L110A2 / FN Minimi 1 m single | M249 family |
| mossberg_fire_A | Sonniss 2024_p6 · Mossberg 12-gauge, 20 m adjacent room | |
| mossberg_fire_B | Sonniss 2016_p1 · Remington 870 12ga, 10 m warehouse | |
| supersonic_crack_A | Sonniss 2018_p3 · bullet_flyby_fast_06 | unused in v3 bank (kept on disk) |

## Newly extracted from the same GDC CDs for this build

| Clip | Source | Window |
|---|---|---|
| mortar_A / mortar_B | Sonniss 2015_p1 · Coll Anderson · EFX EXT Mortar Explosion 08 | 0.17–2.17, 2.52–4.52 |
| mk44_A / mk44_B | Sonniss 2016_p2 · Automatic Cannon - MK44 - 03 - Single Shot with Report 03 | 0.22–2.22, 2.00–4.00 |
| explosion_A | Sonniss 2018_p3 · explosion_large_07 | 0.05–2.55 |
| arc_A / arc_B | Sonniss 2018_p3 · High Voltage Electric Arcs 2 | 0.87–2.47, 4.12–5.72 |
| shock_A / shock_B | Sonniss 2018_p3 · Damp Electric Shock 8 | 2.47–4.07, 6.82–8.42 |
| fire_A / fire_B | Sonniss 2018_p6 · sm-fire-firewood-small-03-DPAmono | 6.70–8.20, 10.00–11.50 |

## In-game mapping

- Soldiers (MG nest): m4 / AK / SCAR variants (`gun`)
- Auto-turret / trailer gun: M249-family bursts (`lmg`)
- Potato cannon / trebuchet / howitzer: MK44 + mortar + Mossberg (`cannon`)
- Shell / IED explode: large explosion + mortar B (`explode`)
- Tesla coil: electric arcs + damp shock (`zap`)
- Flame pit / ignite: firewood crackle (`flame`, `ignite`)

UI, music, creature, and build sounds stay procedural.

Do **not** use `/workspace/dreading-audio/pack1` or any ElevenLabs-generated pack.
