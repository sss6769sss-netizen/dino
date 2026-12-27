# Dinosaur Mod (NeoForge 1.21.1)

32 dinosaurs — 12 real theropods plus 20 original hybrids — each with 6 color
variants, all tameable and breedable with beef. Built for **Minecraft Java
1.21.1** on **NeoForge**.

This project was hand-written in a sandboxed environment with no access to
Mojang's or NeoForge's servers, so it could **not** be compiled or tested here.
Everything is written carefully against the documented 1.21.1 NeoForge API,
but you must build it yourself (see below) and you may need to fix one or two
small API mismatches if NeoForge changed something the docs didn't show me.
`docs.neoforged.net/docs/1.21.1/` is the best place to check anything that
doesn't compile.

## What's in it

**12 base theropods** (spawn naturally in the wild, in fitting biomes):
Tyrannosaurus Rex, Velociraptor, Deinonychus, Utahraptor, Spinosaurus,
Allosaurus, Carnotaurus, Giganotosaurus, Dilophosaurus, Therizinosaurus,
Compsognathus, Baryonyx.

**20 original hybrids** (spawn egg / breeding only — these are "lab-made",
not wild animals, so they don't spawn naturally):
Tyrannoraptor, Spinotaurus, Allovenator, Giganychus, Utahtyrant,
Dilophovenator, Therizinotaurus, Compsoraptor, Baryotyrant, Carnoraptor,
Spinoraptor, Alloraptor, Gigatyrant, Dilophoraptor, Therizinoraptor,
Compsovenator, Carnotyrant, Spinogigas, Allotaurus, Deinorops — each one
combines the stats and silhouette of two of the base theropods above. (The
franchise's "Indominus Rex" itself is someone else's IP, so these are new,
unique names/combinations instead of a copy of it.)

**6 color variants per creature** (192 textures total, procedurally
generated): Normal, Albino, Melanistic, Striped, Spotted, and the rare
Golden variant.

**Taming & breeding**: every dinosaur, tame or wild, is tempted and tamed by
offering raw or cooked beef (same mechanic as wolves). A tamed dinosaur sits
on command, follows and defends its owner, can be healed with more beef, and
two tamed, well-fed (bred) dinosaurs of the *same* species produce a baby of
a random parent's variant. Hybrids must be obtained via spawn egg or by
breeding two tamed hybrids of that same hybrid species — they don't
interbreed with each other or with base species.

## How this project is organized

- `generator/species_data.py` — the single source of truth: every species'
  name, stats, and look, in one readable Python list.
- `generator/generate.py` — turns that list into everything data-driven:
  `src/main/resources/dinomod_species.json` (read by the mod at runtime),
  the lang file, loot tables, spawn-egg item models, the biome spawn
  modifier, and all 192 entity textures (procedurally painted).
- `src/main/java/com/dinomod/mod/` — the Java mod:
  - `DinoSpecies` / `DinoSpeciesRegistry` — loads `dinomod_species.json`.
  - `registry/` — `ModEntityTypes`, `ModItems` (spawn eggs),
    `ModCreativeTabs`, all built by looping over every species instead of
    32 hand-written entries.
  - `entity/TheropodEntity` — the one entity class used by all 32
    dinosaurs; which species/stats/behaviour apply is resolved from the
    entity's own registry name.
  - `client/` — one shared, data-driven model/renderer
    (`TheropodModel`/`TheropodRenderer`) used for every dinosaur; a
    creature's silhouette differs by overall scale plus toggled parts
    (tiny arms, sail, head crest) driven by its species data.

If you ever want to re-tune stats, add a theropod, or add more hybrids, edit
`generator/species_data.py` and rerun `python3 generator/generate.py` — it
regenerates everything above for you (needs Python 3 + Pillow:
`pip install pillow`).

## Building the .jar

You need **Java 21** and an internet connection (first build downloads
Minecraft/NeoForge/mappings, ~1-2 GB, from Mojang's and NeoForge's servers).

```bash
cd dinomod
./gradlew build        # Windows: gradlew.bat build
```

The finished mod jar appears at `build/libs/dinomod-1.0.0.jar`. Drop that
into your NeoForge 1.21.1 instance's `mods/` folder.

To test it without packaging first:

```bash
./gradlew runClient
```

### If the build fails

This was written without being able to compile it, so if `./gradlew build`
reports an error in one specific file, it's most likely one small API detail
(a renamed class/method) rather than a structural problem. Paste the error
into an AI assistant or check the file(s) it names against
https://docs.neoforged.net/docs/1.21.1/ — the architecture (one entity class,
data-driven registration, shared model) stays the same regardless.

## Getting a dinosaur

Spawn eggs for all 32 species are in the creative inventory under the
**Dinosaur Mod** tab, and via `/give @s dinomod:tyrannosaurus_rex_spawn_egg`
(swap in any species id from `generator/species_data.py`). Base theropods
also spawn naturally: raptors/compys/dilophosaurs in forests, utahraptors/
carnotaurs/baryonyx in jungles, rexes/carnotaurs/giganotosaurs in badlands
and savannas, spinosaurs/baryonyx near rivers and swamps.

Right-click a wild dinosaur with beef (raw or cooked) repeatedly to tame it;
right-click a tame one with beef to heal it, feed two tamed ones to breed
them, or right-click empty-handed to toggle sit/follow.
