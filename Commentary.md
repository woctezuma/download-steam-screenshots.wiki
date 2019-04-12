# Commentary

In the results below, Steam screenshots are matched based on features from a neural net.
Features can be either concatenated, or merged via a pooling process (average or maximum pooling).

For each game, retrieved screenshots are shown, from left to right and from top to bottom, sorted by decreasing similarity with the query. Therefore, except for games which are not available in my store region (Europe), the top leftmost screenshot is also the query.

## Concatenation of features

The perspective of the scene is often similar in matched screenshots.
Moreover, the points of interest, e.g. the main character, are often located in the same position in the matched images.
The images show meaningful similarities in terms of:

- view: first-person, isometric, 2D, etc.,
- texture: grass, foam, clouds, fireworks, lasers, lights, tiles,
- image content: trees, water, buildings, cars, planes, doorways, windows, hands, moon-like white disk,
- game coating: a main screen, black stripes.

Top-down view, with a focal point in the center, with water and grass:
![Dota 2](img/xCwiFaO.jpg)
---

Buildings, with no character except one zombie:
![TF2](img/LpciOwI.jpg)
---

Character shooting from the bottom left corner:
![Unturned](img/V8s6wbp.png)
---

Similar perspective, often with an element to the right of the screen, e.g. a humanoid shooting with a rifle:
![Warframe](img/CKaH3LG.jpg)
---

Part of the weapon, similar to a guillotine or a doorway:
![Heroes & Generals](img/6FX3ZN2.png)
---

Similar perspective and landscape (water, clouds), and a Comanche helicopter on two images:
![HL2 Lost Coast](img/JDhGfGz.jpg)
---

Foam:
![War Thunder](img/dIejVt7.png)
---

2D grid:
![Garry's Mod](img/u6ObDEF.jpg)
---

Perspective:
![CS Source](img/XxWyayB.png)
---

Planes:
![CS Condition Zero](img/4YC6Eui.png)
---

Fireworks:
![H1Z1](img/qJQzx7G.jpg)
---

Cars and perspective:
![GTA V](img/tCShmcu.jpg)
---

Characters fighting:
![Path of Exile](img/yBYZu1s.png)
---

Buildings:
![Terraria](img/PvXsQxl.jpg)
---

Cities:
![Civ 5](img/rdR6i4G.png)
---

Lasers:
![SMITE](img/GawCWUB.jpg)

FPS:
![HL Deathmatch](img/xvQfX4q.jpg)

Cars, tiles:
![Rocket League](img/KgFwM2y.jpg)

Black stripes:
![Day of Defeat](img/eOenw3p.jpg)

Forest:
![HL2 Episode 2](img/MirvPxv.jpg)
---
![Last Man Standing](img/4AqOuDb.jpg)

Clicker games:
![Clicker Heroes](img/mHfAh3I.png)

Main menu and awards:
![Life is Strange](img/c3bxOa9.png)

Hands, moon:
![A Story About My Uncle](img/0wa87W1.png)

RTS:
![Age of Empires](img/Z3EwDu5.jpg)

Witcher series:
![Witcher](img/e9ikHbW.png)
---

Layout:
![Cities](img/i4PufPL.jpg)
---

Isometric view:
![Don't Starve](img/hmIxSTL.jpg)
---

2D:
![Fallout Shelter](img/ycOUDrd.png)
---

Black shape on a white background. Very similar screenshot #6:
![Limbo](img/ACxyDFY.png)
---

Cards:
![Slay the Spire](img/yKUTK9q.png)
---

Landscape with trees:
![Sekiro](img/DcO6VOC.png)

## Average pooling

Similar results.

Area of effect:
![Dota 2](img/fv56qAC.jpg)
---

No texture:
![Unturned](img/L1YWk7q.png)
---

Similar colors:
![Warframe](img/gKTSczc.png)
---

Stairs:
![Payday 2](img/VrneEu8.png)
---

Long road/railroad:
![CS Source](img/TYPDaMg.png)
---

Metal ruins among the vegetation:
![Portal 2](img/OcNveFC.png)
---

Planes, potentially crashed:
![CS Condition Zero](img/E13L6TQ.png)
---

Disks:
![Portal](img/DStLeby.png)
---

Fireworks:
![H1Z1](img/cpUR7CS.png)
---

Cars:
![GTA V](img/QvVsV8A.png)
---

Buildings:
![Terraria](img/uCyG36P.jpg)
---

Pylons in the sky:
![Civ 5](img/7ryKkII.png)
---

Laser in the center:
![Smite](img/zE4uod6.png)
---

FPS:
![HL Deathmatch](img/0AaZDy9.jpg)
---

T-Rex:
![Monster Hunter World](img/pdr2R02.jpg)
---

Isometric view of a desert:
![Don't Starve Together](img/uZtt1g3.jpg)
---

Stripes:
![Day of Defeat](img/0n2TNak.png)
---

Cloudy sky with an explosion:
![Hitman 2](img/4ci5T1v.png)
---

Foliage:
![HL2 Episode 2](img/dDMp9Eq.jpg)
---

Computer windows:
![Wallpaper Engine](img/DfVB94v.png)
---

Forest:
![theHunter](img/4ilikAQ.png)
---

Windows:
![Infestation](img/JqXRzrN.png)
---

Perspective:
![Witcher 3](img/mZNL1Qw.png)
---

Layout:
![Cities](img/ay7pxHS.png)
---

Crafting:
![Don't Starve](img/4BikFzg.jpg)
---

Lights in the dark:
![Killing Floor](img/PYFrhri.png)
---

View:
![Creativerse](img/YktbfbR.png)
---

Car crash:
![GTA IV](img/OpL6lCR.png)
---

Humanoid character with a weapon:
![For Honor](img/NylTBjj.png)
---

Cloudy sky:
![Bioshock Infinite](img/0OsJjTJ.png)
---

Black shape on a white foggy background:
![Limbo](img/DqUJ47X.png)
---

2D platformer:
![Celeste](img/GKj7raP.png)

## Maximum pooling

Similar results.

Fireworks:
![H1Z1](img/2i0IEoR.png)
---

Cars:
![GTA V](img/SDifNel.png)
---

Grass:
![ARK Survival](img/4YYrMgs.png)
---
![theHunter](img/VMhKE1l.png)
---

Different matches compared to previous methods:
![Limbo](img/ZslJCCe.png)
---

Character in front of a valley:
![Sekiro](img/2zjeBAa.jpg)
---
