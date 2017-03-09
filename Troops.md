# **TROOPS**

Troops are controllable units that both player and AI control to domain the game. In this page we are going to clarify all atributes and stats for all the units we are plannig to use in the game.


***

* **Atributes**:

   * **Hit Points:** Is a number that defines how much life will have our units so we can know when it'll die.
   * **Attack:** Number that refer's how much base damage will apply this unit for every atack used int the battlefield.  It use this formula: ![](http://vignette2.wikia.nocookie.net/ageofempires/images/f/f7/DamageFormula_AoE.png/revision/latest?cb=20160313181358)
   * **Attack Bonusses:** Is an extra attack amount that a unit or unit class has when attacking a certain unit or unit class. 
   * **Acuracy:** It's an atributte for the class archer and means a percentage of probabilities that have the unit to hit the atack.
   * **Frame Delay** It determines the number of frames (which measure time) a unit needs before attacking a newly selected target.
   * **Range:** It's the number of cells that means how far our unit can attack to an enemy.
   * **Rate of Fire:** is the determinant of the speed at which a unit attacks. It is a measurement of time between two attacks.
   * **Mele Armor:** attacks are applied against armor of the corresponding type. If a unit (or Building) doesn't have a certain kind of armor, the corresponding attack will do nothing. All units have two basic types of Armor, melee armor (simply called 'Armor') and pierce armor. Depending on the unit type, unit may have additional armors like cavalry armor, which will allow bonus damage to apply. Those additional armors are usually 0, so the bonus damage will fully apply (exceptions include Cataphract and Condottiero.) If an armor value is not equal to 0, the damage is reduced by this value. (Units almost always have nonnegative armor, the only exception being Rams.) For the exact formula, see Attack.
   * **Pierce Armor:** Unlike ordinary armor which resists melee damage, pierce armor resists missile damage.
   * **Armor Classes:** Are semi-hidden unit attributes. They are necessary to make attack bonuses work correctly. It will define the type of our unit.
   * **Line Of Sight:** Is the distance that our unit is able to see, the rest of it will be placed with fogg of war.
   * **Garrison:** To garrison a unit means to put it inside a unit or building. Once units are inside, the garrisoning building gains an attack, or a greater attack. Units can be garrisoned in a building by selecting the units the player wants garrisoned, holding ALT, and then right clicking the building.


***

* **Villager:**

![](http://vignette1.wikia.nocookie.net/ageofempires/images/9/9e/Villagers_00.png/revision/latest?cb=20160201232153)

Is a civilian unit in Age of Empires II that can be trained at the Town Center. They are the backbone of every civilizations' economy. Villagers are the only unit in the game to be either male or female. The Town Center randomly decides which gender it assigns to a newly created Villager. Villagers perform various tasks, the most important being gathering resources and constructing buildings.

 * **Unit Info:**
   * **Type:** Civilian
   * **Civilitzation:** All civilizations
   * **Age:** Dark Age
   * **Trained At:** Town Center
   * **Training Time:** 25s
 * **Training Cost:** 
   * **Food:** 50
 * **Stats:** 
   * **Hit Points:** 25
   * **Attack:** 3 melee
   * **Attack Bonuses:** +6 vs Stone Defense | +3 vs Buildings
   * **Rate Of Fire:** 2.03
   * **Range:** 0
   * **Mele Armor:** 0
   * **Range:** 0
   * **Pierce Armor:** 0
   * **Speed:** 0.8
   * **Line Of Sight:** 4


***
* **Barracks**

 * **Militia:**

 ![](http://vignette1.wikia.nocookie.net/ageofempires/images/f/fb/MilitiaIcon.jpg/revision/latest?cb=20151202184737)

The Militia is an infantry unit in Age of Empires II that can be trained at the Barracks. It is the first trainable military unit and the only one available in the Dark Age. The Militia is ineffective after the Dark Age.

  * **Unit Info:**
    * **Type:** Infantry
    * **Civilitzation:** All civilizations
    * **Age:** Dark Age
    * **Trained At:** Barracks
    * **Training Time:** 21s
  * **Training Cost:** 
    * **Food:** 60
    * **Gold:** 20
  * **Stats:** 
    * **Hit Points:** 40
    * **Attack:** 4 melee
    * **Rate Of Fire:** 2.03
    * **Mele Armor:** 0
    * **Range:** 0
    * **Pierce Armor:** 1
    * **Speed:** 0.9
    * **Line Of Sight:** 4
  * **Unit Evolution:** 
    * **Upgrades to:** Man-at-Arms
    * **Upgrade Cost:** 100 Food, 45 Gold
    * **Upgrade Time:** 40s 

* **Man-at-arms:**

 ![](http://vignette4.wikia.nocookie.net/ageofempires/images/7/7c/ManAtArmsIcon.jpg/revision/latest?cb=20151202184742)

The Man-at-Arms is an infantry unit in Age of Empires II that can be trained at the Barracks once the Feudal Age is reached. They hold a strong advantage against most units in the Feudal Age, making them an effective unit at disrupting an opponent's economy.

  * **Unit Info:**
    * **Type:** Infantry
    * **Civilitzation:** All civilizations
    * **Age:** Feudal Age
    * **Trained At:** Barracks
    * **Training Time:** 21s
  * **Training Cost:** 
    * **Food:** 60
    * **Gold:** 20
  * **Stats:** 
    * **Hit Points:** 45
    * **Attack:** 6 melee
    * **Attack Bonuses:** +2 vs Eagle Warrior | +2 vs Standard Building
    * **Rate Of Fire:** 2.03
    * **Mele Armor:** 0
    * **Pierce Armor:** 1
    * **Armor Classes:** Infantry
    * **Speed:** 0.9
    * **Line Of Sight:** 4
  * **Unit Evolution:** 
    * **Upgrades from:** Militia
    * **Upgrades to:** Long Swordman
    * **Upgrade Cost:** 200 Food, 65 Gold
    * **Upgrade Time:** 40s 

* **Long Swordman:**

 ![](http://vignette3.wikia.nocookie.net/ageofempires/images/7/71/LongswordsManIcon.jpg/revision/latest?cb=20151202185246)

The Long Swordsman is an infantry unit in Age of Empires II that can be trained at the Barracks once the Castle Age is reached.

  * **Unit Info:**
    * **Type:** Infantry
    * **Civilitzation:** All civilizations
    * **Age:** Castle Age
    * **Trained At:** Barracks
    * **Training Time:** 21s
  * **Training Cost:** 
    * **Food:** 60
    * **Gold:** 20
  * **Stats:** 
    * **Hit Points:** 60
    * **Attack:** 9 melee
    * **Attack Bonuses:** +6 vs Eagle Warrior | +3 vs Standard Building
    * **Rate Of Fire:** 2.03
    * **Mele Armor:** 0
    * **Pierce Armor:** 1
    * **Armor Classes:** Infantry
    * **Speed:** 0.9
    * **Line Of Sight:** 4
  * **Unit Evolution:** 
    * **Upgrades from:** Man-at-Arms
    * **Upgrades to:** Two-Handed Swordman
    * **Upgrade Cost:** 300 Food, 100 Gold
    * **Upgrade Time:** 75s

* **Champion:**

 ![](http://vignette3.wikia.nocookie.net/ageofempires/images/7/71/LongswordsManIcon.jpg/revision/latest?cb=20151202185246)

The Champion is an infantry unit in Age of Empires II that can be trained at the Barracks once the Imperial Age is reached. It is the final tier in the Militia line.

  * **Unit Info:**
    * **Type:** Infantry
    * **Civilitzation:** All civilizations
    * **Age:** Imperial Age
    * **Trained At:** Barracks
    * **Training Time:** 21s
  * **Training Cost:** 
    * **Food:** 60
    * **Gold:** 20
  * **Stats:** 
    * **Hit Points:** 70
    * **Attack:** 13 melee
    * **Attack Bonuses:** +8 vs Eagle Warrior | +4 vs Standard Building
    * **Rate Of Fire:** 2.03
    * **Mele Armor:** 1
    * **Pierce Armor:** 1
    * **Armor Classes:** Infantry
    * **Speed:** 0.9
    * **Line Of Sight:** 5
  * **Unit Evolution:** 
    * **Upgrades from:** Two-Handed Swordman
   
* **Spearman:**

 ![](http://vignette1.wikia.nocookie.net/ageofempires/images/4/45/SpearmanIcon.jpg/revision/latest?cb=20151202191252)

The Spearman is an infantry unit in Age of Empires II that can be trained at the Barracks once the Feudal Age is reached. They are a good early cavalry-counter, but are weak against virtually everything else. If not upgraded, a Spearman is one of only two military units (the other one being the Skirmisher) to lose outright to a Villager with Loom.

  * **Unit Info:**
    * **Type:** Infantry
    * **Civilitzation:** All civilizations
    * **Age:** Feudal Age
    * **Trained At:** Barracks
    * **Training Time:** 21s
  * **Training Cost:** 
    * **Wood:** 25
    * **Food:** 35
  * **Stats:** 
    * **Hit Points:** 45
    * **Attack:** 3 melee
    * **Attack Bonuses:** +15 vs Cavalry | +15 vs War Elephant |+9 vs Camel | +1 vs Eagle Warrior | +1 vs Standard Building
    * **Rate Of Fire:** 3.03
    * **Mele Armor:** 0
    * **Pierce Armor:** 0
    * **Armor Classes:** Infantry Spearman
    * **Speed:** 1
    * **Line Of Sight:** 4
  * **Unit Evolution:** 
    * **Upgrades to:** Pikeman
    * **Upgrade Cost:** 210 Food, 90 Gold
    * **Upgrade Time:** 45s 

* **Pikeman:**

 ![](http://vignette1.wikia.nocookie.net/ageofempires/images/d/d8/PikemanIcon.jpg/revision/latest?cb=20151202191259)

The Pikeman is an infantry unit in Age of Empires II that can be trained at the Barracks once the Castle Age is reached. They are an excellent cavalry-counter. They are weak against anything outside the cavalry section, but make up for it by being one of the cheapest military unit in the game.

  * **Unit Info:**
    * **Type:** Infantry
    * **Civilitzation:** All civilizations
    * **Age:** Castle Age
    * **Trained At:** Barracks
    * **Training Time:** 22s
  * **Training Cost:** 
    * **Wood:** 25
    * **Food:** 35
  * **Stats:** 
    * **Hit Points:** 55
    * **Attack:** 4 melee
    * **Attack Bonuses:** +25 vs War Elephant | +22 vs Cavalry | +16 vs Camel | +1 vs Eagle Warrior |+1 vs Standard Building
    * **Rate Of Fire:** 3.05
    * **Mele Armor:** 0
    * **Pierce Armor:** 0
    * **Armor Classes:** Infantry Spearman
    * **Speed:** 1
    * **Line Of Sight:** 4
  * **Unit Evolution:**
    * **Upgrade From:** Spearman
    * **Upgrades to:** Halbedier
    * **Upgrade Cost:** 300 Food, 600 Gold
    * **Upgrade Time:** 50s

* **Halberdier:**

 ![](http://vignette4.wikia.nocookie.net/ageofempires/images/4/46/HalberdierIcon.jpg/revision/latest?cb=20151202191953)

The Halberdier is an infantry unit in Age of Empires II: The Conquerors that can be trained at the Barracks once the Imperial Age is reached. The Halberdier has a huge attack bonus against cavalry, particularly War Elephants. They are weak against almost anything outside the cavalry section, but make up for it by being one of the cheapest military unit in the game.

  * **Unit Info:**
    * **Type:** Infantry
    * **Civilitzation:** All civilizations
    * **Age:** Imperial Age
    * **Trained At:** Barracks
    * **Training Time:** 22s
  * **Training Cost:** 
    * **Wood:** 25
    * **Food:** 35
  * **Stats:** 
    * **Hit Points:** 60
    * **Attack:** 6 melee
    * **Attack Bonuses:** +32 vs Cavalry | +28 vs War Elephant | +17 vs Camel | +1 vs Eagle Warrior | +1 vs Standard Building
    * **Rate Of Fire:** 3.05
    * **Mele Armor:** 0
    * **Pierce Armor:** 0
    * **Armor Classes:** Infantry Spearman
    * **Speed:** 1
    * **Line Of Sight:** 4
  * **Unit Evolution:**
    * **Upgrade From:** Pikeman
   

***

* **Archery Range**

* **Archer:**

 ![](http://vignette2.wikia.nocookie.net/ageofempires/images/8/89/ArcherIcon.jpg/revision/latest?cb=20151203051052)

The Archer is an archer unit in Age of Empires II that can be trained at the Archery Range. While mediocre in terms of attack, HP, and armor, it compensates for that by having a ranged attack, which can easily decimate enemy infantry of early Ages.

  * **Unit Info:**
    * **Type:** Archer
    * **Civilitzation:** All civilizations
    * **Age:** Feudal Age
    * **Trained At:** Archery Range
    * **Training Time:** 35s
  * **Training Cost:** 
    * **Wood:** 25
    * **Gold:** 45
  * **Stats:** 
    * **Hit Points:** 30
    * **Attack:** 4 pierce
    * **Attack Bonuses:** +3 vs Spearman
    * **Rate Of Fire:** 2.03
    * **Frame Delay:** 5
    * **Range:** 4
    * **Accuracy:** 80%
    * **Mele Armor:** 0
    * **Pierce Armor:** 1
    * **Speed:** 0.96
    * **Line Of Sight:** 6
  * **Unit Evolution:** 
    * **Upgrades to:** Crossbowman
    * **Upgrade Cost:** 125 Food, 75 Gold
    * **Upgrade Time:** 35s 

* **Crosbowman:**

 ![](http://vignette1.wikia.nocookie.net/ageofempires/images/c/cd/CrossbowmanIcon.jpg/revision/latest?cb=20151203051100)

The Crossbowman is an archer unit in Age of Empires II that can be trained at the Archery Range once the Castle Age is reached. It is good against infantry and Villagers, but struggles against cavalry, Skirmishers, and siege weapons.

  * **Unit Info:**
    * **Type:** Archer
    * **Civilitzation:** All civilizations
    * **Age:** Castle Age
    * **Trained At:** Archery Range
    * **Training Time:** 27s
  * **Training Cost:** 
    * **Wood:** 25
    * **Gold:** 45
  * **Stats:** 
    * **Hit Points:** 35
    * **Attack:** 5 pierce
    * **Attack Bonuses:** +3 vs Spearman
    * **Rate Of Fire:** 2.03
    * **Frame Delay:** 5
    * **Range:** 5
    * **Accuracy:** 85%
    * **Mele Armor:** 0
    * **Pierce Armor:** 0
    * **Speed:** 0.96
    * **Line Of Sight:** 7
  * **Unit Evolution:** 
    * **Upgrades From:** Archer
    * **Upgrades to:** Arbalest
    * **Upgrade Cost:** 350 Food, 300 Gold
    * **Upgrade Time:** 50s 

* **Arbalest:**

 ![](http://vignette1.wikia.nocookie.net/ageofempires/images/f/fb/ArbalestIcon.jpg/revision/latest?cb=20151203051411)

The Arbalest is an archer unit in Age of Empires II that can be trained at the Archery Range once the Imperial Age is reached. It is the final tier in the Archer line.

  * **Unit Info:**
    * **Type:** Archer
    * **Civilitzation:** All civilizations
    * **Age:** Imperial Age
    * **Trained At:** Archery Range
    * **Training Time:** 27s
  * **Training Cost:** 
    * **Wood:** 25
    * **Gold:** 45
  * **Stats:** 
    * **Hit Points:** 40
    * **Attack:** 6 pierce
    * **Attack Bonuses:** +3 vs Spearman
    * **Rate Of Fire:** 2.03
    * **Frame Delay:** 5
    * **Range:** 5
    * **Accuracy:** 90%
    * **Mele Armor:** 0
    * **Pierce Armor:** 0
    * **Speed:** 0.96
    * **Line Of Sight:** 7
  * **Unit Evolution:** 
    * **Upgrades From:** Crossbowman

* **Skirmisher:**

 ![](http://vignette2.wikia.nocookie.net/ageofempires/images/e/e5/SkirmisherIcon.jpg/revision/latest?cb=20151203052246)

The Skirmisher is an anti-archer ranged unit in Age of Empires II that can be trained at the Archery Range. Skirmishers are similar to the Slinger in Age of Empires.

  * **Unit Info:**
    * **Type:** Archer
    * **Civilitzation:** All civilizations
    * **Age:** Feudal Age
    * **Trained At:** Archery Range
    * **Training Time:** 22s
  * **Training Cost:** 
    * **Wood:** 35
    * **Food:** 25
  * **Stats:** 
    * **Hit Points:** 30
    * **Attack:** 2 pierce
    * **Attack Bonuses:** +3 vs Spearman | +3 vs Spearman
    * **Rate Of Fire:** 3.05
    * **Frame Delay:** 5
    * **Range:** 4
    * **Accuracy:** 90%
    * **Mele Armor:** 0
    * **Pierce Armor:** 3
    * **Speed:** 0.96
    * **Line Of Sight:** 6
  * **Unit Evolution:** 
    * **Upgrades to:** Elite Skirmisher
    * **Upgrade Cost:** 200 Wood, 100 Gold
    * **Upgrade Time:** 50s 

* **Elite Skirmisher:**

 ![](http://vignette2.wikia.nocookie.net/ageofempires/images/e/e5/SkirmisherIcon.jpg/revision/latest?cb=20151203052246)

The Elite Skirmisher is an anti-archer ranged unit in Age of Empires II that can be trained at the Archery Range once the Castle Age is reached. They have an attack bonus against archers and, as opposed to its predecessor, an extra attack bonus against Cavalry Archers. They also have increased hit points, attack power, and pierce armor. This makes Elite Skirmishers more useful against other ranged units even beyond the Castle Age.

  * **Unit Info:**
    * **Type:** Archer
    * **Civilitzation:** All civilizations
    * **Age:** Feudal Age
    * **Trained At:** Archery Range
    * **Training Time:** 22s
  * **Training Cost:** 
    * **Wood:** 35
    * **Food:** 25
  * **Stats:** 
    * **Hit Points:** 35
    * **Attack:** 3 pierce
    * **Attack Bonuses:** +4 vs Spearman | +3 vs Archer | +2 vs Cavalry Archer
    * **Rate Of Fire:** 3.05
    * **Frame Delay:** 5
    * **Range:** 5
    * **Accuracy:** 90%
    * **Mele Armor:** 0
    * **Pierce Armor:** 4
    * **Speed:** 0.96
    * **Line Of Sight:** 7
  * **Unit Evolution:** 
    * **Upgrades From:** Skirmisher
    * **Upgrades to:** Imperial Skirmisher
    * **Upgrade Cost:** 300 Wood, 450 Gold
    * **Upgrade Time:** 50s 

* **Cavalry Archer:**

 ![](http://vignette2.wikia.nocookie.net/ageofempires/images/d/d5/CavalryArcherIcon.jpg/revision/latest?cb=20151203064552)

The Cavalry Archer is a mounted archer unit in Age of Empires II that can be trained at the Archery Range once the Castle Age is reached. Its high speed and ranged attack make it excellent harasser, a hit-and-runner, and a good counter for infantry units. With enough micromanagement, a small force of Cavalry Archers can take out whole contingents of foot-soldiers

  * **Unit Info:**
    * **Type:** Archer, Cavalry
    * **Civilitzation:** Aztecs Incas Mayans
    * **Age:** Castle Age
    * **Trained At:** Archery Range
    * **Training Time:** 34s
  * **Training Cost:** 
    * **Wood:** 40
    * **Good:** 60
  * **Stats:** 
    * **Hit Points:** 50
    * **Attack:** 6 pierce
    * **Attack Bonuses:** +2 vs Spearman 
    * **Rate Of Fire:** 2.03
    * **Frame Delay:** 10
    * **Range:** 4
    * **Accuracy:** 50%
    * **Mele Armor:** 0
    * **Pierce Armor:** 0
    * **Armor Classes:** Archer Cavalry Archer Cavalry
    * **Speed:** 1.4
    * **Line Of Sight:** 5
  * **Unit Evolution:** 
    * **Upgrades to:** Heavy Cavalry Archer
    * **Upgrade Cost:** 900 Food, 500 Gold
    * **Upgrade Time:** 50s 

* **Heavy Cavalry Archer:**

 ![](http://vignette2.wikia.nocookie.net/ageofempires/images/9/98/HeavyCavArcherIcon.jpg/revision/latest?cb=20151203064547)

The Heavy Cavalry Archer is a mounted archer unit in Age of Empires II that can be trained at the Archery Range once the Imperial Age is reached.

  * **Unit Info:**
    * **Type:** Cavalry Archer
    * **Civilitzation:** All except Aztecs Incas Italians Malay Mayans Portuguese Teutons Vikings
    * **Age:** Imperial Age
    * **Trained At:** Archery Range
    * **Training Time:** 27s
  * **Training Cost:** 
    * **Wood:** 40
    * **Gold:** 60
  * **Stats:** 
    * **Hit Points:** 60
    * **Attack:** 7 pierce
    * **Attack Bonuses:** +2 vs Spearman 
    * **Rate Of Fire:** 2.03
    * **Frame Delay:** 10
    * **Range:** 4
    * **Accuracy:** 50%
    * **Mele Armor:** 1
    * **Pierce Armor:** 0
    * **Armor Classes:** Archer Cavalry Archer Cavalry
    * **Speed:** 1.4
    * **Line Of Sight:** 6
  * **Unit Evolution:** 
    * **Upgrades From:** Cavalry Archer
   

***

* **Stable:**

* **Scout Cavalry:**

 ![](http://vignette1.wikia.nocookie.net/ageofempires/images/7/72/ScoutCavalryIcon.jpg/revision/latest?cb=20151203065724)

The Scout Cavalry is a light cavalry unit in Age of Empires II that can be trained at the Stable. It has a weak attack, but they are quick and are effective against enemy Villagers and Archers from the Feudal Age on.

  * **Unit Info:**
    * **Type:** Cavalry
    * **Civilitzation:** All civilizations
    * **Age:** Feudal Age
    * **Trained At:** Stable
    * **Training Time:** 30s
  * **Training Cost:** 
    * **Food:** 80
  * **Stats:** 
    * **Hit Points:** 45
    * **Attack:** 3 (+2 upon Feudal Age)
    * **Attack Bonuses:** +6 vs Monk
    * **Rate Of Fire:** 2.03
    * **Mele Armor:** 0
    * **Pierce Armor:** 2
    * **Armor Classes:** Cavalry
    * **Speed:** 1.2 (+0.35 upon Feudal Age)
    * **Line Of Sight:** 6 Feudal Age, 8 Castle Age, 10 Imperial Age
  * **Unit Evolution:**
    * **Upgrades to:** Light Cavalry
    * **Upgrade Cost:** 150 Food, 50 Gold
    * **Upgrade Time:** 45s 

* **Light Cavalry:**

 ![](http://vignette3.wikia.nocookie.net/ageofempires/images/e/ed/LightCavalryIcon.jpg/revision/latest?cb=20151203065718)

The Light Cavalry is a fast unit with resistance to conversion that excels at taking down enemy archers, Monks, and siege weapons. Its combat abilities against other melee units such as other cavalry units or infantry is severely limited, though.

  * **Unit Info:**
    * **Type:** Cavalry
    * **Civilitzation:** All civilizations
    * **Age:** Castle Age
    * **Trained At:** Stable
    * **Training Time:** 30s
  * **Training Cost:** 
    * **Food:** 80
  * **Stats:** 
    * **Hit Points:** 60
    * **Attack:** 7 mele
    * **Attack Bonuses:** +10 vs Monk
    * **Rate Of Fire:** 2.03
    * **Mele Armor:** 0
    * **Pierce Armor:** 2
    * **Armor Classes:** Cavalry
    * **Speed:** 1.5
    * **Line Of Sight:** 8 Castle Age, 10 Imperial Age
  * **Unit Evolution:**
    * **Upgrades From:** Scout Cavalry 
    * **Upgrades to:** Hussar
    * **Upgrade Cost:** 500 Food, 600 Gold
    * **Upgrade Time:** 50s 

* **Hussar:**

 ![](http://vignette3.wikia.nocookie.net/ageofempires/images/2/28/HussarIcon.jpg/revision/latest?cb=20151203070311)

The Hussar is a light cavalry unit in Age of Empires II: The Conquerors that can be trained at the Stable once the Imperial Age is reached. They are quick, have decent pierce armor and high Line of Sight as well as an innate resistance to conversion, and an attack bonus against Monks.

  * **Unit Info:**
    * **Type:** Cavalry
    * **Civilitzation:** All civilizations
    * **Age:** Imperial Age
    * **Trained At:** Stable
    * **Training Time:** 30s
  * **Training Cost:** 
    * **Food:** 80
  * **Stats:** 
    * **Hit Points:** 75
    * **Attack:** 7 mele
    * **Attack Bonuses:** +12 vs Monk
    * **Rate Of Fire:** 1.93
    * **Mele Armor:** 0
    * **Pierce Armor:** 2
    * **Armor Classes:** Cavalry
    * **Speed:** 1.5
    * **Line Of Sight:** 10
  * **Unit Evolution:**
    * **Upgrades From:** Light Cavalry 

* **Knight:**

 ![](http://vignette3.wikia.nocookie.net/ageofempires/images/f/f3/KnightIcon.jpg/revision/latest?cb=20151203104639)

The Knight is a heavy cavalry unit in Age of Empires II that can be trained at the Stable once the Castle Age is reached. Their ability to slaughter infantry, archers, lesser cavalry, and siege weapons is unparalleled in the Castle Age, where they often form the primary fighting force.

  * **Unit Info:**
    * **Type:** Cavalry
    * **Civilitzation:** All civilizations
    * **Age:** Castle Age
    * **Trained At:** Stable
    * **Training Time:** 30s
  * **Training Cost:** 
    * **Food:** 60
    * **Gold:** 75
  * **Stats:** 
    * **Hit Points:** 100
    * **Attack:** 10 mele
    * **Rate Of Fire:** 1.83
    * **Mele Armor:** 2
    * **Pierce Armor:** 2
    * **Armor Classes:** Cavalry
    * **Speed:** 1.35
    * **Line Of Sight:** 4
  * **Unit Evolution:**
    * **Upgrades to:** Cavalier
    * **Upgrade Cost:** 300 Food, 300 Gold
    * **Upgrade Time:** 100s 

* **Cavalier:**

 ![](http://vignette2.wikia.nocookie.net/ageofempires/images/8/80/CavalierIcon.jpg/revision/latest?cb=20151203104632)

  * **Unit Info:**
    * **Type:** Cavalry
    * **Civilitzation:** All civilizations
    * **Age:** Imperial Age
    * **Trained At:** Stable
    * **Training Time:** 30s
  * **Training Cost:** 
    * **Food:** 60
    * **Gold:** 75
  * **Stats:** 
    * **Hit Points:** 120
    * **Attack:** 12 mele
    * **Rate Of Fire:** 1.83
    * **Mele Armor:** 2
    * **Pierce Armor:** 2
    * **Armor Classes:** Cavalry
    * **Speed:** 1.35
    * **Line Of Sight:** 4
  * **Unit Evolution:**
    * **Upgrades From:** Knight
    * **Upgrades to:** Paladin
    * **Upgrade Cost:** 1300 Food, 750 Gold
    * **Upgrade Time:** 170s 

* **Paladin:**

 ![](http://vignette2.wikia.nocookie.net/ageofempires/images/7/75/PaladinIcon.jpg/revision/latest?cb=20151203104938)

The Paladin is a heavy cavalry unit in Age of Empires II that can be trained at the Stable once the Imperial Age is reached. Like most other cavalry, Paladins are very agile, though they cannot match the speed of Light Cavalry. They are effective for wiping out almost any unit in the game. However, they are susceptible to the weaknesses of all cavalry units.

  * **Unit Info:**
    * **Type:** Cavalry
    * **Civilitzation:** All civilizations
    * **Age:** Imperial Age
    * **Trained At:** Stable
    * **Training Time:** 30s
  * **Training Cost:** 
    * **Food:** 60
    * **Gold:** 75
  * **Stats:** 
    * **Hit Points:** 160
    * **Attack:** 14 mele
    * **Rate Of Fire:** 1.93
    * **Mele Armor:** 2
    * **Pierce Armor:** 3
    * **Armor Classes:** Cavalry
    * **Speed:** 1.35
    * **Line Of Sight:** 5
  * **Unit Evolution:**
    * **Upgrades From:** Cavalier

***

* **Siege Worshop**
* **Battering Ram:**

  ![](http://vignette1.wikia.nocookie.net/ageofempires/images/1/15/BatteringRamIcon.jpg/revision/latest?cb=20151204004303)

The Battering Ram is a non-ranged siege unit in Age of Empires II that can be trained at the Siege Workshop. It has a huge attack bonus against buildings and is nearly impervious to arrow fire.

  * **Unit Info:**
    * **Type:** Siege Unit
    * **Civilitzation:** All civilizations
    * **Age:** Castle Age
    * **Trained At:** Siege Worshop
    * **Training Time:** 36s
  * **Training Cost:** 
    * **Wood:** 160
    * **Gold:** 75
  * **Stats:** 
    * **Hit Points:** 175
    * **Attack:** 2 mele
    * **Attack Bonuses:** +125 vs Buildings, +40 vs Siege Weapons
    * **Rate Of Fire:** 5
    * **Mele Armor:** -3
    * **Pierce Armor:** 180
    * **Armor Classes:** Siege Weapon, Ram
    * **Speed:** 0.5 (+0.05 per every unit garrisoned)
    * **Garrison:** 4
    * **Line Of Sight:** 3
  * **Unit Evolution:**
    * **Upgrades To:** Capped Ram
    * **Upgrades Cost:** 300 Food
    * **Upgrades Time:** 50 s

* **Mangonel:**

  ![](http://vignette4.wikia.nocookie.net/ageofempires/images/1/1c/MangonelIcon.jpg/revision/latest?cb=20151204005459)

The Mangonel is a ranged siege unit in Age of Empires II that can be trained at the Siege Workshop. It is primarily used against large groups of enemies. Its high attack and splash damage make it a powerful unit, especially against archers and slow-moving units.

  * **Unit Info:**
    * **Type:** Siege Unit
    * **Civilitzation:** All civilizations
    * **Age:** Castle Age
    * **Trained At:** Siege Worshop
    * **Training Time:** 46s
  * **Training Cost:** 
    * **Wood:** 160
    * **Gold:** 135
  * **Stats:** 
    * **Hit Points:** 50
    * **Attack:** 40 mele
    * **Attack Bonuses:** +35 vs Buildings, +12 vs Siege Weapons
    * **Rate Of Fire:** 6
    * **Range:** 7
    * **Minimum Range:** 3
    * **Accuracy:** 100%
    * **Mele Armor:** 0
    * **Pierce Armor:** 6
    * **Armor Classes:** Siege Weapon
    * **Speed:** 0.6
    * **Line Of Sight:** 9
  * **Unit Evolution:**
    * **Upgrades To:** Onager
    * **Upgrades Cost:** 800 Food 500 Gold
    * **Upgrades Time:** 75 s

 * **Capped Ram:**


  ![](http://vignette3.wikia.nocookie.net/ageofempires/images/4/4c/CappedRamIcon.jpg/revision/latest?cb=20151204004258)

The Capped Ram is a non-ranged siege unit in Age of Empires II that can be trained at the Siege Workshop once the Imperial Age is reached. Other than the Battering Ram, the head of the Ram is now capped with a metal head, thus making it stronger against buildings. 

  * **Unit Info:**
    * **Type:** Siege Unit
    * **Civilitzation:** All civilizations
    * **Age:** Imperial Age
    * **Trained At:** Siege Worshop
    * **Training Time:** 36s
  * **Training Cost:** 
    * **Wood:** 160
    * **Gold:** 75
  * **Stats:** 
    * **Hit Points:** 200
    * **Attack:** 3 mele
    * **Attack Bonuses:** +150vs Buildings, +50 vs Siege Weapons
    * **Rate Of Fire:** 5
    * **Mele Armor:** -3
    * **Pierce Armor:** 190
    * **Armor Classes:** Siege Weapon, Ram(+1)
    * **Speed:** 0.5
    * **Garrison:** 5
    * **Line Of Sight:** 3
  * **Unit Evolution:**
    * **Upgraded From:** Battering Ram
    * **Upgrades To:** Siege Ram
    * **Upgrades Cost:** 1000 Food 
    * **Upgrades Time:** 75 s

* **Onager:**

  ![](http://vignette1.wikia.nocookie.net/ageofempires/images/c/c0/OnagerIcon.jpg/revision/latest?cb=20151204005506)

The Onager is a ranged siege unit in Age of Empires II that can be trained at the Siege Workshop once the Imperial Age is reached. It is primarily used against large groups of enemies. Its high attack and splash damage make it a powerful unit, especially against archers and slow-moving units.

  * **Unit Info:**
    * **Type:** Siege Unit
    * **Civilitzation:** All civilizations
    * **Age:** Imperial Age
    * **Trained At:** Siege Worshop
    * **Training Time:** 46s
  * **Training Cost:** 
    * **Wood:** 160
    * **Gold:** 135
  * **Stats:** 
    * **Hit Points:** 60
    * **Attack:** 50 mele
    * **Attack Bonuses:** +45 vs Buildings, +12 vs Siege Weapons
    * **Rate Of Fire:** 6
    * **Range:** 8
    * **Minimum Range:** 3
    * **Accuracy:** 100%
    * **Mele Armor:** 0
    * **Pierce Armor:** 7
    * **Armor Classes:** Siege Weapon
    * **Speed:** 0.6
    * **Line Of Sight:** 10
  * **Unit Evolution:**
    * **Upgraded From:** Mangonel
    * **Upgrades To:** Siege Onager
    * **Upgrades Cost:** 1450 Food 1000 Gold
    * **Upgrades Time:** 150 s

* **Siege Ram:**


  ![](http://vignette1.wikia.nocookie.net/ageofempires/images/0/04/SiegeRamIcon.jpg/revision/latest?cb=20151204004619)

The Siege Ram is a non-ranged siege unit in Age of Empires II that can be trained at the Siege Workshop once the Imperial Age is reached. The wet hides have been replaced by metal roof armor for increased durability and strength. It is stronger than the Capped Ram, slightly faster, has an increased splash damage radius, and can garrison up to six foot units (infantry, archers, or Villagers), but only infantry units improve the speed and attack against buildings. 

  * **Unit Info:**
    * **Type:** Siege Unit
    * **Civilitzation:** All civilizations
    * **Age:** Imperial Age
    * **Trained At:** Siege Worshop
    * **Training Time:** 36s
  * **Training Cost:** 
    * **Wood:** 160
    * **Gold:** 75
  * **Stats:** 
    * **Hit Points:** 270
    * **Attack:** 4 mele
    * **Attack Bonuses:** +200vs Buildings, +65 vs Siege Weapons
    * **Rate Of Fire:** 5
    * **Mele Armor:** -3
    * **Pierce Armor:** 195
    * **Armor Classes:** Siege Weapon, Ram(+2)
    * **Speed:** 0.6
    * **Garrison:** 6
    * **Line Of Sight:** 3
  * **Unit Evolution:**
    * **Upgraded From:** Capped Ram

* **Siege Onager:**

  ![](http://vignette1.wikia.nocookie.net/ageofempires/images/f/f1/SiegeOnagerIcon.jpg/revision/latest?cb=20151204005813)

The Siege Onager is a ranged siege unit in Age of Empires II that can be trained at the Siege Workshop once the Imperial Age is reached. It is primarily used against large groups of enemies. Its high attack and splash damage make it a powerful unit, especially against archers and slow-moving units

  * **Unit Info:**
    * **Type:** Siege Unit
    * **Civilitzation:** All civilizations
    * **Age:** Imperial Age
    * **Trained At:** Siege Worshop
    * **Training Time:** 46s
  * **Training Cost:** 
    * **Wood:** 160
    * **Gold:** 135
  * **Stats:** 
    * **Hit Points:** 70
    * **Attack:** 75 mele
    * **Attack Bonuses:** +60 vs Buildings, +12 vs Siege Weapons
    * **Rate Of Fire:** 6
    * **Range:** 8
    * **Minimum Range:** 3
    * **Accuracy:** 100%
    * **Mele Armor:** 0
    * **Pierce Armor:** 8
    * **Armor Classes:** Siege Weapon
    * **Speed:** 0.6
    * **Line Of Sight:** 10
  * **Unit Evolution:**
    * **Upgraded From:** Onager

***

* **Monastery:**

* **Monk:**

   ![](http://vignette2.wikia.nocookie.net/ageofempires/images/e/ee/MonkIcon.jpg/revision/latest?cb=20151208013958)

The Monk is a special unit in Age of Empires II that can be trained at the Monastery. Lacking all means of attack, they still hold a position of power as they are one of only two units being able to convert other units to the player's side (the other being the Missionary). Additionally, the Monk can heal all allied units or their own.

 * **Unit info**
 * **Type:** Monk, Healer
 * **Age:** Castle Age
 * **Trained At:** Monastery
 * **Training Time:** 51s
* **Training Cost:**
 * **Gold:** 100
* **Stats**
 * **Hit Points:** 30
 * **Rate Of Fire:** 62
 * **Range:** 9
 * **Mele Armor:** 0
 * **Pierce Armor:** 0
 * **Armor Classes:** Monk
 * **Speed:** 0.7
 * **Line of Sight:** 11

***

* **Castle**

* **Longbowman:**

   ![](http://vignette3.wikia.nocookie.net/ageofempires/images/0/0c/LongbowmanIcon.jpg/revision/latest?cb=20151203024824)

The Longbowman is the unique unit of the Britons in Age of Empires II. It is a foot archer with a very long range. Longbowmen can be upgraded to Elite Longbowmen in the Imperial Age.

 * **Unit info**
 * **Type:** Archer
 * **Civilization:** Britons
 * **Age:** Castle Age
 * **Trained At:** Castle
 * **Training Time:** 18s
* **Training Cost:**
 * **Gold:** 40
 * **Wood:** 35
* **Stats**
 * **Hit Points:** 35, 40(elite)
 * **Attack:** 6, 7(elite) pierce
 * **Rate Of Fire:** 2.03
 * **Frame Delay:** 5
 * **Range:** 5, 6 (elite)
 * **Mele Armor:** 0
 * **Pierce Armor:** 0, 1(elite)
 * **Armor Classes:** Archer, Unique Unit
 * **Speed:** 0.96
 * **Line of Sight:** 7, 8 (Elite)
* **Unit Evolution:**
    * **Upgrades To:** Elite Longbowman
    * **Upgrades Cost:** 850 Food 850 Gold
    * **Upgrades Time:** 60 s

* **Conquistador:**

   ![](http://vignette3.wikia.nocookie.net/ageofempires/images/f/fe/ConquistadorIcon.jpg/revision/latest?cb=20151203034712)

The Conquistador is the unique unit of the Spanish in Age of Empires II: The Conquerors. It is a mounted gunpowder unit with high armor. Conquistadors can be upgraded to Elite Conquistadors in the Imperial Age.

 * **Unit info**
 * **Type:** Cavalry, Gunpowder Unit
 * **Civilization:** Spanish
 * **Age:** Castle Age
 * **Trained At:** Castle
 * **Training Time:** 24s
* **Training Cost:**
 * **Food:** 60
 * **Gold:** 70
* **Stats**
 * **Hit Points:** 55, 70(elite)
 * **Attack:** 16, 18(elite) pierce
 * **Attack Bonuses:** +4, +6(elite) vs Ram | +2(elite) vs Building
 * **Rate Of Fire:** 2.93
 * **Frame Delay:** 4
 * **Range:** 6
 * **Accuracy:** 65%, 70%(elite)
 * **Mele Armor:** 2
 * **Pierce Armor:** 2
 * **Armor Classes:** Archer, Cavalry, Gunpowder Unit, Unique Unit
 * **Speed:** 1.3
 * **Line of Sight:** 8, 9 (Elite)
* **Unit Evolution:**
    * **Upgrades To:** Elite Conquistador
    * **Upgrades Cost:** 1200 Food 600 Gold
    * **Upgrades Time:** 60 s

***


## [Previous](https://github.com/DeamonRealm/Age_of_Empires_II/wiki/General-analysis-of-the-game) [Next](https://github.com/DeamonRealm/Age_of_Empires_II/wiki/UI-Document)