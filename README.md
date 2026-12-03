<p align="center">
  <a href="https://iantutunaru.itch.io/vermin-lapines-revenge"><img src="docs/banner.png" width="100%" alt="The Vermin: Lapine's Revenge logo beside a rabbit seen from behind. The rabbit stands on a path into a misty forest. Play the game in your browser."></a>
</p>

# Vermin: Lapine's Revenge: a third-person action game from a three-day jam

You are a rabbit with a dagger in a misty forest. A fox runs at you every 10 seconds, and each one takes two
hits. Once in a run you can press Double or Nothing, which doubles your health or drops it to 1. It is for one
player, on a keyboard and mouse.

**[Play it in your browser](https://iantutunaru.itch.io/vermin-lapines-revenge)** (on a computer with a keyboard
and a mouse)

<p align="center">
  <a href="#what-is-in-it">What is in it</a> ·
  <a href="#what-i-wrote">What I wrote</a> ·
  <a href="#what-is-not-done">What is not done</a> ·
  <a href="#where-things-are">Where things are</a> ·
  <a href="#credits">Credits</a>
</p>

<p align="center">
  <b>3</b> days · team of <b>7</b> · <b>395</b> of 781 lines of C# mine · <b>4</b> systems + the jam's limitation
</p>

<p align="center">
  <a href="https://iantutunaru.itch.io/vermin-lapines-revenge"><img src="docs/gameplay.gif" width="216" alt="Six seconds of play. A fox runs up to the rabbit. The rabbit stabs, the fox flashes white, and a second stab makes it vanish. The picture links to the game."></a>
  <img src="docs/shot-menu.png" width="216" alt="The main menu. The rabbit leans on a tree beside a campfire, under the Vermin logo and the buttons Start Game, Credits and Exit.">
  <img src="docs/shot-pause.png" width="216" alt="The pause screen over the forest path, with three wooden buttons: Resume, Double or Nothing and Quit.">
  <img src="docs/shot-gameover.png" width="216" alt="The Game Over panel, drawn as a black ink blot with red letters, above the buttons Retry and Quit. A fox stands behind it and the health bar is empty.">
</p>

A team of seven made it for [Mini Jam 193: Hunters](https://itch.io/jam/mini-jam-193-hunters), from 12 to
15 September 2025. I am Ianis Tutunaru. I led the team and wrote 395 of the game's 781 lines of C#, and Lut Lat
Aung wrote the other 386. The models, the 2D art, the music, the story and the level design are the team's
work, and each person is named under [Credits](#credits). The ground, the trees, the sky and the fire come from
Unity Asset Store packs. No AI tool wrote any of the game. In December 2026 an AI coding agent took those packs
and the rabbit's Mixamo files out of the repo's history and drafted this page, which I checked.

## What is in it

- You see the rabbit from behind. Move with W, A, S, D, look with the mouse, stab with the left mouse button,
  jump with Space and pause with Esc.
- The foxes are 2D sprites in a 3D forest. A new one appears every 10 seconds at one of five points and walks
  to you.
- A fox has 20 health and the dagger takes 10. The first hit flashes the fox white and the second removes it.
- You have 100 health. A fox's touch costs 5, at most once a second.
- Double or Nothing is a button on the pause screen. It works once in a run, at even odds: your health goes to
  200, or it drops to 1. "Double or nothing" was the jam's limitation, the rule every entry had to use.
- There is a main menu, rolling credits, a pause screen and a Game Over panel with Retry.
- The team's musician wrote the music: an orchestral piece on the menu and a bluegrass tune in the level.

## What I wrote

The game's own code is 15 C# scripts with 781 lines, all under `Assets/Scripts`. `git blame` gives me 395 of
them: I wrote six scripts whole and share four more with Lut Lat Aung.

- `SpawnManager` runs a timer, picks one of five spawn points at random and hands the new fox the player as its
  target.
- `AITarget` steers a `NavMeshAgent` to the player over a NavMesh and stops it at attack distance.
- `PlayerAttack` takes the attack action from the Input System and starts the stab animation. A coroutine waits
  0.2 seconds, damages everything inside a trigger area and waits 0.2 seconds more before the next stab.
  `PlayerAttackArea` keeps the list of what stands in that area.
- Damage goes through an interface. The attack asks what it hit for `IDamageable`, and the enemy class answers.
- `DamageFlash` fades a white flash over 0.25 seconds through two properties of a Shader Graph material.
- Double or Nothing is my part of `PlayerStats`, a class Lut Lat Aung started. So are the one-second gap
  between hits and the death animation. In his `Enemy` class the health and damage of the three fox types are
  mine.

Outside the code I set up the project and the third-person controller from Unity's Starter Assets, built the
terrain from the team's level design, and put the player model, the dagger and the fox boss into the scenes.
We worked on one branch for each feature: the repo has 18 branches, and 16 of the 25 commits are mine.

## What is not done

The build on itch.io is the one the jam rated. The last commit is from 28 September 2025.

- **You cannot win.** A run ends only at Game Over.
- **The foxes never stop coming.** The spawner has a field for a cap of 10, and nothing reads it.
- **Only the small fox appears.** The code has numbers for a medium and a large fox. Nothing uses the medium
  one, and the large one is set only on the boss.
- **The fox boss stands still.** It is in the level, but its scripts are switched off and it has no collider,
  so it does not chase and cannot be hit. The attack branch I wrote for it in `AITarget` never runs.
- **A fox has no death animation.** The code starts one and destroys the fox in the same frame.
- **Stamina does nothing.** It drains while you move, and no code reads it.
- **Esc on the Game Over panel opens the pause screen** on top of it.
- **Exit stops the browser build.** The Exit button on the menu quits the game and leaves the frame black until
  you reload the page.
- **The story scene is not in the playable build.** Lut Lat Aung added it on 25 September 2025, after the jam.
  The build on itch.io is the jam's.
- **A clone does not open complete.** Eight Asset Store packs and the rabbit's Mixamo files are not in the
  repo, see Run it locally. I have not opened the project from a fresh clone with them put back.
- **No automated tests.**

## Where things are

| Path | What it holds |
| --- | --- |
| `Assets/Scripts/` | the 15 scripts: `Enemy`, `Player`, `Managers` and `Interfaces`, and five for menus, pause, story and credits at the top |
| `Assets/Scenes/` | `Main-Menu`, `Level2FoxBoss` (the level), `Credits` and `Storyline`; `SampleScene` is not used |
| `Assets/Prefabs/` | the player, `Enemy-2D` (the fox that spawns), `BossFox`, the NavMesh, the terrain and the map boundary |
| `Assets/Shader/` | the Shader Graph for the hit flash and the lit sprite shaders |
| `Assets/Animation/` | the fox sprite's animation clips and controllers |
| `Assets/Input/` | the Input System actions |
| `Assets/Imports/Bunny`, `Fox` | the team's 3D models and textures, and the fox's animations |
| `Assets/Imports/Sprites`, `Audio` | the team's 2D art and music |
| `Assets/Imports/Starter Assets` | Unity's third-person controller |
| `docs/` | the pictures on this page |

<details>
<summary><b>Run it locally</b></summary>

<br>

You need Unity 2022.3.51f1. The packages install themselves from `Packages/manifest.json`.

The level and the menu use eight free Unity Asset Store packs that are not in this repo, because their licence
does not allow it. Import them before you open a scene, or the ground, the trees, the sky and the fire will be
missing:

1. [AllSky Free](https://assetstore.unity.com/packages/2d/textures-materials/sky/allsky-free-10-sky-skybox-set-146014) by rpgwhitelock
2. [Outdoor Ground Textures](https://assetstore.unity.com/packages/2d/textures-materials/floors/outdoor-ground-textures-12555) by A dog's life software
3. [Conifers [BOTD]](https://assetstore.unity.com/packages/3d/vegetation/trees/conifers-botd-142076) by forst
4. [Realistic Terrain Textures FREE](https://assetstore.unity.com/packages/2d/textures-materials/floors/realistic-terrain-textures-free-279940) by Objective Environment
5. [Terrain Textures Pack Free](https://assetstore.unity.com/packages/2d/textures-materials/floors/terrain-textures-pack-free-139542) by Objective Environment
6. [Yughues Free Bushes](https://assetstore.unity.com/packages/3d/vegetation/plants/yughues-free-bushes-13168) by Nobiax / Yughues
7. [Mountain Terrain, Rocks and Tree](https://assetstore.unity.com/packages/3d/environments/landscapes/mountain-terrain-rocks-and-tree-97905) by Jermesa Studio
8. [Free Fire VFX](https://assetstore.unity.com/packages/vfx/particles/fire-explosions/free-fire-vfx-266227) by Vefects

Then:

1. Clone the repo and add its folder in Unity Hub.
2. Import the eight packs through the Package Manager, under My Assets.
3. Open `Assets/Scenes/Main-Menu.unity` and press Play.

`.gitignore` lists the eight pack folders under `Assets/Imports` and `Assets/Vefects`, so that a commit cannot
put them back. Move each pack there after the import if Unity put it somewhere else.

The rabbit's Mixamo files are not in the repo either, for the same reason. They are ten FBX files from Adobe's
[Mixamo](https://www.mixamo.com), downloaded for the rabbit's model: Standing Idle, Walking, Running, Jumping,
Sprinting Forward Roll, Stabbing, Dying Backwards and three Standing Melee Attack clips. The player's prefab
takes the rabbit's mesh and avatar from Standing Idle, so without that file the prefab has no rabbit to draw.
`Running.anim` and `Walking.anim` from the same folder are out as well. The `.meta` files of all twelve are
still in the repo, so a file put back into `Assets/Imports/Bunny/Animations` under its old name keeps its ID in
Unity. I have not tried that. `.gitignore` lists the folder's `.fbx` and `.anim` files.

A WebGL build from a clone gets Unity's standard page around the game. The build on itch.io has a changed page
that fills the frame, and that page is not in this repo.

</details>

## Credits

The team, as on the game's page:

- **Ianon (Ianis Tutunaru):** Game Development, Game Design, Texture Work; Team Lead, Unity Dev
- **Rain (Enola Harribey):** 3D Modelling, Texture Work, Animations, Rigging
- **PeaceWithTrees (Ian):** Musician, Track Creation, SFX
- **Alex (Lut Lat Aung):** Game Development, Game Design, Unity Dev
- **Senapi (Mack):** 2D Asset Creation, Sprites, Vector Graphics, UI Design
- **MousyTheWriter:** Writer and Ideation
- **Jeff Jones:** Game Design and Level Design; Testing, QA

Everything else:

- **Engine:** Unity 2022.3.51f1 with the Universal Render Pipeline, AI Navigation, the Input System, Cinemachine
  and TextMesh Pro.
- **Player movement and camera:** the third-person character controller of Unity's Starter Assets, under the
  Unity Companion License. The licence is in `THIRD-PARTY-NOTICES.md`.
- **The rabbit's rig and animations:** from Adobe's [Mixamo](https://www.mixamo.com). The files are not in
  this repo, see Run it locally.
- **Sky, ground, trees, bushes, rocks and fire:** the eight Unity Asset Store packs listed under Run it
  locally, each under the Standard Unity Asset Store EULA.
- **The jam:** [Mini Jam 193: Hunters](https://itch.io/jam/mini-jam-193-hunters), with the limitation "Double
  or nothing".

The code is under the GPL-3.0, see `LICENSE`. Starter Assets and the Asset Store packs keep their own licences.
