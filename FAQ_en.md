# FAQ

## EOS_Resources
* How much CPU staking should I do?
  - 3 EOS is sufficient when the chain is free, but occasionally it is less than 100 EOS when it is filled with spam. It is recommended to staking at least 15 EOS.
* Why is the price of CPU staking going up?
  - The CPU staking price fluctuates proportionally to the load on the chain network. Sometimes it can be temporarily more expensive because of a stress test or an airdrop.
* How much NET staking should I do?
  - 0.1 EOS is sufficient.
* How much RAM is needed?
  - EOS Knights does not charge the user for storing the data(RAM usage), but we pay for it.
* My account ram was full recently, are you sure you don't use it?
  - No, we don't. If you play a game that consumes your RAM, such as Monster EOS or coin airdrop, you may run out of RAM.


## Game_General
* What do you need to play games?
  - Requires an EOS account. https://eosknights.io/new/account/ko/
  - Need a Scatter Wallet. https://get-scatter.com/
    - Create EOS Scatter Wallet:https://www.youtube.com/watch?time_continue=184&v=3mnOMV6hwwo
  - 15 EOS CPU staking is recommended for a smooth play.
  - At the beginning of the game, at least 0.1 EOS must exist in the account for the hero purchase fee(first hero purchase 0.1 EOS, second hero purchase 0.2 EOS, third hero purchase 0.4 EOS).
* Where can I play the web version?
  - Playable in chrome browser. https://game.eosknights.io/
* Is there an official blog where I can hear about games?
  - Developing Story is being delivered through a developer blog. https://steemit.com/@raindays
  - News is being delivered through Telegram Channel. https://t.me/eosknightsnewseng
* Is there an official community channel?
  - Telegram Channel is in operation. https://t.me/joinchat/IAL3EwvtSVMml_qkYPXbrw
* Can I play from one PC to multiple accounts at the same time?
  - Not possible because the scanner does not support multi-login.
* Can I register one account with another PC (home, company)?
  Yes, it is.
* Please recommend a good game review to help with the game.
  - https://steemit.com/trending/eosknights
* Is there a mobile version?
  - Scatter can only be played as a web version now, scatter mobile version is not yet officially open, but we will be opening a mobile (Android) version shortly.
* Can I check my game items on the block chain?
  - visualize the EOS Knights blockchain data by blocks.io
  - https://bloks.io/account/{EOS account name}#name-items

## Play_Game
#### General
* Is it good to do rebirth often?
  - There are advantages and disadvantages. Frequent rebirth can help you get materials faster, but you don't get floor drop bonus, so you're less likely to get good materials.
  - It will also consume CPU time (resources).
* Is it normal that a hero wields only a knife and there is nothing I can do?
  - It's idle game. User action is less, and is a game that collects material and produces item while resurrecting.
* Is inventory growing more and more expensive?
  - Yes. It is expandable up to four times and increases to 0.1 / 0.2 / 0.4 / 0.8 EOS.
* automatic battle support? even if I turn off the game?
  - Yes. Heroes hunt goblins even when the game is off. We don't record hunting every time. it's calculated at the time of the rebirth and recorded in the blockchain.
* Does the EOS be consumed by the rebirth?
  - No.
* Are there different weapons that can be worn by hero?
  - Sword can be worn by any hero, and each hero can wear his or her own weapon.
  - knights: axe, Archer: Bow, mage: Staff
* Is the order of items to be dropped the same as that of knights, archer and mage?
  - Yes, that's right

#### Stats
* I don't know the difference between hp and defense.
  - Hp is good in the beginning, and damage is dampened by the ratio of defense, and the later the better.
* What is good about high luck?
  - High luck results in higher drop rate. That is, if you're lucky, you'll be more likely to get a better material. Click the 'Drop Bonus' message at top of the game screen to find out more about the drop rate.

#### Magic Water
* Where can I use magic water?
  - Used for item upgrade, hero level-up, and pet gacha(pickout).
* How do I get a magic water?
  - Magic water can be obtained as compensation for rebirth or by deleting materials/items. You can also buy it by EOS.
* What is the Magic Water Drop Bonus?
  - In proportion to kills, one magic water is given per 50 kills of each hero. There are luck and high floors bonuses.
     - luck bonus (10% increase per 100 luck) ex) 1500 luck -> 150% +
     - high floors bonus (0.2% increase per floor)
        - Less than 100 floors: 50 Kill 1 Magic Water
        - Over 100 floors: 50 kills 1.2 Magic Water (20% bonus)
        - Over 500 floors: 50 kills 2 Magic Water (100% bonus)
        - Over 1000 floors: 50 Kill 3 Magic Water (200% bonus)

* Magic water acquisition by floor

  | floor | magic water | with luck 300 | with luck 500 |
  |---|----|---|----|
  | 1 | 1 | 1 | 2 |
  | 10 | 3 | 3 | 4 |
  | 20 | 4 | 5 | 6 |
  | 30 | 6 | 8 | 10 |
  | 50 | 11 | 14 | 17 |
  | 70 | 16 | 21 | 24 |
  | 100 | 24 | 31 | 36 |
  | 200 | 56 | 73 | 84 |
  | 300 | 96 | 125 | 144 |
  | 500 | 200 | 260 | 300 |
  | 700 | 336 | 437 | 504 |
  | 1,000 | 600 | 780 | 900 |
  | 3,000 | 1,800 | 2,340 | 2,700 |
  | 5,000 | 3,000 | 3,900 | 4,500 |
  | 7,000 | 4,200 | 5,460 | 6,300 |
  | 10,000 | 6,000 | 7,800 | 9,000 |


#### Drop Rate
* Please explain the drape rate in more detail.
  - When the goblins die, not everyone drops the material.
  - It is the probability of material dropping per each kill.
  - If the drop rate is 30%, 30 materials will be dropped when you kill 100 goblins.
  - When you rebirth, you will acquire the best material among the dropped materials.

* How is the drop rate calculated?
  - Total drop rate is the sum of the values below.
  - Stage drop rate
  - Stage drop rate * luck / (luck + 777)
  - Floor bonus (0.02% per floor)

* Stage drop rate

  | stage | drop rate |
  |---|----|
  | Green field | 22% |
  | Rocky hill | 23% |
  | Shining Valley | 24% |
  | Cursed desert | 28% |
  | Red Lake | 29% |
  | Pindos Rock | 30% |
  | Dark Forest | 33% |
  | Pig Beach | 34% |
  | Bora Volcano | 35% |

* When there are three heroes, please let me know the expected value of acquiring each hero's unique, legend, and ancient material based on the number of floors during the resurrection.
  - Assuming that each hero's luck is 100.

  | floor | unique | legend | ancient |
  |---|----|---|----|
  | 200 | 4.15% | 0.26% | 0% |
  | 300 | 6.2%  | 0.4% | 0% |
  | 1000 | 25.6% | 1.8% | 0.12% |
  | 2000 | 53.7% | 4.7% | 0.3% |
  | 3000 | 72.3% | 7.7% | 0.5% |
  | 6000 | 92.3% | 14.8% | 1% |

* Luck
  - You have the chance to additional drop rate with luck stat.
  - formula: stage drop rate * luck / (luck + 777)
  - eg) Pindos Rock, luck 777: 30 * 777 (777 + 777) = 15
  - additional drop rate is 15%

* Floor bonus
  - There is a 2% additional drop rate when reaching the 100th floor.

* Example
  - 500F, Pindos Rock, Luck 777, Archer, 2,000 kill
  - Stage drop rate: 30%
  - Luck bonus: 30 * 777 (777 + 777) = 15%
  - Floor bonus: 10%
  - Total drop rate: 55%
  - Total drop materials: 2000 * 0.55 = 1,100
  - When you rebirth, you will acquire the best material among the 1,100 dropped materials.

* Drop rate for Pet Expedition
![](https://github.com/bada-studio/knight_doc/blob/master/images/PetExpDropRate.png?raw=true)

* Drop rate per each material
![](https://github.com/bada-studio/knight_doc/blob/master/images/droprate.png?raw=true)
  - 0: Wood, Bronze, Bison Bone, Cotton, Sapphire
  - 4: Superior Smelting Stone, Pyrites, Bison Horn, Chain Fabric, Opal
  - 7: Luminous Evening Primrose, Mithryl, Pterosaur Claw, Pterosaur Leather, Peridot
  - 10: The Giant's Blood, Bloodium, Pterosaur Claw, Ancient Dragon's Leather, Lapis Lazuli

* Probability that there will be 4th rare material among 1,100 materials?
  - probability, 4th (p): 0.008211901543
  - probability, not 4th = 1-p
  - probability, not 4th, 1,100 times consecutive: (1-p)^1100
  - probability, 4th, at least once: 1-(1-p)^1100 = 99.988%

* Probability that there will be 7th unique material among 1,100 materials?
  - probability, 7th (p): 0.0001283109616
  - probability, not 7th = 1-p
  - probability, not 7th, 1,100 times consecutive: (1-p)^1100
  - probability, 7th, at least once: 1-(1-p)^1100 = 13.164%

* Probability that there will be 10th legendary material among 1,100 materials?
  - probability, 10th (p): 0.000008019435101
  - probability, not 10th = 1-p
  - probability, not 10th, 1,100 times consecutive: (1-p)^1100
  - probability, 10th, at least once: 1-(1-p)^1100 = 0.878%

* Is luck sum of three heroes in the drop rate formula?
  - No. Luck only applies to each hero.
* What's good about going up to the high floor?
  - Floor number (monster kill number / 10) and good item drop rate are proportional. In addition, there is an additional drop rate bonus of 0.02% per floor.(1000 floor -> 20% drop rate bonus)
* What are the minimum number of floor required for each material grade?
  - Unicorns: from 100 floors, Legend: from 200 floors, Ancient: from 500 floors
* Is there any penalty for removing and attaching pets or items?
  - No. The final kill count calculation and material drop decision are determined by the status of the hero at rebirth time.
* Please tell us how your item score is calculated.
  - It is calculated as the sum of basic stat and additional stats.
  - The default value of the stat 1 will be deducted from the score.
```
  stat1 = item.stat1 - (rule.stat1 - rule.stat1RandRange)
  stat2 = item.stat2
  stat3 = item.stat3

  stat1Max = rule.stat1RandRange * 2
  stat2Max = rule.stat2 + rule.stat2RandRange
  stat3Max = rule.stat3 + rule.stat3RandRange

  score = (stat1 + stat2 + stat3) / (stat1Max + stat2Max + stat3Max) * 100
```


#### Level_Up
* Do I get accumulated experience point without level up of a hero or a pet?
  - Yes, it is.
* Is base item important when strengthening(level up) item?
  - Yes. You need good base equipment. It is advantageous to grow good item into the base as the base equipment's stats increases to % as a result of level-up. The number of options also follows the base equipment. This means that options that are not present in the base item are not added further by item level-up.
* I am curious about the stats increasing rate when items level up.
  - Each level up adds 20% (2lv) / 40% (3lv) / 80% (4lv) / 160% (5lv) to the base capacity. That is, it's important to have a good base capability of one level item because it's rising at a rate.
* I wonder the number of items that goes into the level up.
  - One (2lv), two (3lv), four (4lv), and eight (5lv) are required for each level up. When considering the initial base item, the total number required for a 5 level up items is 16.
* If I use 2 level equipment as reinforcement material, is it recognized as two items?
  - Yes. When obtaining a good item, the existing reinforced item can be used as a material. But we have to bear the extra damage of the magic water.

#### Trouble_Shooting
* The error "rule has not been downloaded" is occurred continuously.
  - If you run a connection test at https://rpc.eosys.io/v1/chain/get_info and you don't have access, it's likely to be a firewall issue. Check your network environment.
* I try to adopt a pet, but it does not work and keep loading. What should I do?
  - Make sure that the scatter authentication window is not hidden from the screen.
  - If you don't see a scanner window, please refresh the game screen.
* 'there is insufficient CPU resources' error.
  - Please do more CPU stockings or wait for CPU resources to be reclaimed before playing.
  - For those of you with low CPU staking, it's also a good idea not to have rebirth very often.
* I made an item, but I can't see it.
  - refresh game screen.
  - Sometimes a blockchain is overwritten with a longer blockchain, and the production transaction can be cancelled, but the material is still there when refresh game.
* I double-clicked the item on sale and it disappeared.
  - Occurs when sales are complete but UI renewal is not successful. Please pull and refresh page.
  - 'Menu - Sales' shows the latest five sales records.
