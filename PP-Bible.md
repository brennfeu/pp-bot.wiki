___Important Note: This is an old project that friends and I started. I do NOT approve of everything in this bot (far from it actually), I'm just the guy that actually coded the thing.___  
# ___Steam Game___

There's a steam game inspired by the bot. It's still in beta and more or less abandoned, but it's there.  
You can take a look at it here: https://store.steampowered.com/app/1422150/PP_Puncher/

# ___PP Arbitrator___

__Bot Invite Link:__ https://discordapp.com/oauth2/authorize?&client_id=535822887114768405&scope=bot  
__PP Punch Server:__ https://discord.gg/BsYfmjG  
This bot allows you to play PP Punch Duels in discord. It's actually an rpg strategy fighting game.  

__NOTE:__ If you want to learn about the bot for the first time, I'd recommend you use the '_[tag_the_bot] tutorial_' command.

## ___Rules:___

Each turn, each fighter selects a move. Then, there is DEX roll: DEX+[0-50]. If the results are the same +-10, both fighters use their move.  
Else, only the one with the higher result do.  
When you miss a move, you get +5 DEX stackable effect. It gets back to normal when you manage to play a move.  
  
Each move has specific actions, and only 5 are allowed for 1 turn. There are also events that may occur every turn.  
When a STR value is at 0 or below, it means you lost!  

### __Cheats and illegal moves:__
You can try to cheat by using another move not allowed for this turn, but you have 50% chance to get caught.  
If you don't have a charge but try using a priest move, you have 80% (regular move) or 95% (special move) chance getting caught.  
You always get caught cheating animated / infernal moves.  

If you get caught cheating and/or using an illegal move, you get -10 STR and -20 DEX, and you skip your turn. You have 10% chance being disqualified and automatically lose the fight.  
You can't get caught if the arbitrator is blind.  

## ___Stats:___

70 __STR__ = The strength of your moves, and also is your __HP__.  
30 __DEX__ = The probability to hit your move, against the DEX of your opponent.  
  
Both stats have no cap, meaning they can go higher and higher. They can also be negative, though having negative STR means death.

### __Fighting Styles:__

__Big PP:__ +10 STR, -5 DEX.  
__Fast PP:__ +5 DEX, -10 STR.  
__Drunken PP:__ -15 DEX, 1/2 chance to be immune to pain and get no damage.  
__Alien PP:__ -10 STR, +3 haemorrhage on opponent when attacked.  
__Scarred PP:__ -10 STR, damaging an opponent has 10% chance to remove his DEX for 1 turn.  
__Hockey Puck PP__: -45 STR, -45 DEX hahaha!  
  
Having them all grants the __Ultimate PP__, which grants 50+10*[number of styles obtained in battle] STR and DEX.   

## ___Moves:___

"_this.STR_" means the STR value of the fighter using the move.  
"_opponent.STR_" means the STR value of the opponent of the fighter using the move.  
"_Illegal(X%)_" means that the move is illegal and the judge has X% chance to catch you.

### __Common Moves:__

__Flex Bro__: Gives to the fighter between 30 and 200 STR. -20 DEX to hit.  
__High Five Bro__: If both fighters use this move, they both win.  
_(Alternate Effect)_: If both fighters use this move, they both win, if move passes, inflicts 10 + this.STR/10 damage.  
__Hologram / Middle Finger__: Inflicts 500 damage to your opponent. -40 DEX to hit.  
__Punching PP__: Inflicts 10 + this.STR/10 damage to your opponent.  
__Punching PP Really Hard__: Inflicts 20 + this.STR/8 damage to your opponent. -10 DEX to hit.  

### __Regular Moves:__

__Alert__: Plays the same move you picked the turn before. If used as the first move, plays a random one instead.  
__Barrel__: Doubles every damage for this turn. Always plays, has priority.  
_(Alternate Effect)_: Both fighters take 200 damage.  
__Big Guy__: Sets your opponent's DEX at 0 next turn. Always plays.  
__Big Satan__: Each fighter play 5 random moves. (3 out of them are forced to be legal ones). -20 DEX to hit.  
_(Alternate Effect)_: Send back all attacks damage for 3 turns.  
__Bombardment__: Inflicts 1000 damage to both fighters. Illegal(60%).  
__Boomerang__: Makes your moves happen twice for the next 3 turns.  
__Brennijov / Brenn__: Randomly shuffles every fighter's STR and DEX (+-50).  
__Brocketeer Dive__: Inflicts 10 + this.STR/10 damage to your opponent. Opponent gets 0 DEX next turn. Illegal(25%).  
__Bronan Slam__: Gets a one-time 5x damage multiplier, sets DEX at 0 until you land a hit. Stacks and always plays if already charging.  
__Bullet__: Inflicts 20 + this.STR/5 damage to your opponent. Both fighters lose 20 DEX. -20 DEX to hit.    
__Cheers Bro__: Grants Drunken PP (and its bonuses) for the battle and +5 DEX. If the player did not have a drunken PP, gets +10 DEX instead of +5 DEX. Always plays.   
__Confused__: Plays a random move.  
__Dead Bro__: Grants Fast PP (and its bonuses) for the battle and +5 DEX. Always plays.  
__Disemboweled__: Inflicts 25 damage. Increase Kidney Curse by 1.  
__Explosion__ (only appear after "Suicide Mook" has been used): If a suicide bombing has been planned, inflicts 5000 damage to the opponent. Illegal(40%).  
_(Alternate Effect)_: If has N-Word pass, inflicts 5000 damage to the opponent, else self inflict the damage.  
__Facehugged__: Illegal moves can be used freely next turn. Has 33% chance to be permanent. Illegal(60%).  
__Facehugger__: Opponent has his STR divided by 2 and gets Alien PP. -10 DEX to hit.  
__Headless__: Inflicts 50 damage. Increase Kidney Curse by 1.  
__High Five Emote__: Holds the attack selection for the next turn. If the arbitrator was blind, unblinds him and the user recieves +20 DEX. The move always passes if the arbitratory is blind.  
__HoBro__: Reverses healing and damage for this turn. Always plays, gets priority.  
__Knockback__: Reverses the natural STR values between you and your opponent. -10 DEX to hit.  
__Laughing Soul__: Uses a random gods regular and special moves. Works for both fighters when used by non-fighters. Illegal(20%).  
_(Alternate Effect)_: Heals 50 STR per moves your opponent missed.  
__Living God / Soup Calhoun__: Grants 10000 STR and 10000 DEX. Always plays. Illegal(98%).  
_(Alternate Effect)_: Grants a random Requiem.  
__Meat Bro__: Removes all bad status effects. Cannot be circumcised after that. +20 DEX to hit.  
__Melt Bro__: Returns 10% of all attacks damage to your opponent for 3 turns.  
__Mook Grenade / Doom Reverse__: If you get below 0 STR in the next 3 turns, you survive with 10 STR, but the item is used.  
_(Alternate Effect)_: Opponent takes 50 damage and has 0 DEX next turn.  
__Perhaps__: Skips your turn. However if you have Ultimate PP, it has 4 possible outcome: Forces events to happen every turn, Tries to use the "Living God" move (33% chance), Doubles natural stats of both fighters, or Forces both fighters' DEX to 0.  
__Pregnant Bro__: Grants Big PP (and its bonuses) for the battle and +20 STR. Always plays.   
__Piggy__: Removes the boner and heals some STR per turn. It stacks based on the Fibonacci sequence, and moves up by 3 steps every time.  
__Red Pill__: Grants +5 STR and +3 DEX. Both values are multiplied by the number of times this move has previously been used by the fighter.  
__Riot Shield__: Grants a shield that will reflect the next attack damage on the opponent. Doesn't work on bosses. -20 DEX to hit.  
__Root Of Nuisance / Pudding__: Abandons the fight (sets your health at -999999999).  
__Roundhouse Kick__: Inflicts (20 + this.STR/5)*3 damage to your opponent. -10 DEX for this turn. Illegal(30%).  
__Satan__: Possesses your opponent's PP. He will select the next attack as yours in the next turn. -10 DEX to hit.  
__Save Me Sign__: Heals 50 STR, can be used by non-fighters in which case both fighters gets healed.  
__SawBlade__: Adds this.STR/15 haemorrhage on the opponent. 10% chance to add the Scarred PP fighting style to the opponent.  
__Scout__: Gets +20 DEX next turn. Always plays.  
__Spook Bro / Overcircumcised__: Becomes immune to all bad status effect, and have your STR divided by 2. Cannot be overcircumcised or circumcised again after that. +20 DEX to hit.  
__Steel__: Reduces every damage to 10% for this turn. Always plays, gets priority.  
__Suicide Mook__: Plans a suicide bombing (allows to use the "Explosion" move). Illegal(40%).  
_(Alternate Effect)_: Gets N-Word Pass (allows to use the "Explosion" move).  
__Tank__: Cannot get damaged this turn, inflicts 1000 damage to your opponent. The protection always plays. Illegal(80%).  
__Time Kick__: Grants a Hockey Puck PP for the battle. If you didn't have one, gets +10 DEX.  
__Trap Sign__: If the opponent uses his move this turn, he will have 0 DEX next turn. Always plays.  
_(Alternate Effect)_: If move passes, gets a doom-reverse.  
__Turkey Bomb__: Both fighters heal 300 STR, but they also explode in 5 turns, dealing 1000 damage. Eating again resets the clock. Removes circumcision and turns overcircumcision into circumcision.  
__YES / Truffle Historian__: A random fighter plays between 1 and 25 random moves. -20 DEX to hit.  
_(Alternate Effect)_: Grants a random god.  

### __Infernal Moves:__
These moves can appear in the movepool during Infernal Fireland. They can also very rarely appear in a normal fight, and they add 34 to the move count. You always get caught cheating these moves.  
  
__0x33s Aviators__: Makes infernal abilities (guitar/synth solos) moves twice as powerful.  
__Bone Glove__: Applies a bleed that's based on the next attacks damage. Illegal(60%).  
__Bone Helm__: Your attacks damage are reduced by 10%, but 5% gets inflicted as bleed damage.  
__Brain Of Confusion__: Makes the opponent choose a random move for 2 turns.  
__Demon Heart__: Gets a random eldritch god and 5 madness points.  
__Gravity Globe__: In reversed gravity, lower DEX allows to hit while higher doesn't. Always plays.  
__Hive Pack__: Grants 10% chance every turn to put the opponent's DEX to 0 for 1 or 2 turns. +20% for first use.  
__Royal Gel__: If no boss fight, summons a Pudding Blob that only attacks the opponent, else, makes the current boss focus the opponent next turn. Illegal(50%).  
__Shield Of Cthulhu__: Grants a shield that will cancel the next 3 attacks. Charges stacks.  
__Shiny Stone__: Heals you this.STR/10 HP whenever your move misses. Always plays.  
__Shrimpy Truffle__: Grants a pet that will save you when you will take the decisive damage.  
__Soaring Insignia__: Makes buffs have 50% chance to last a turn longer every turn.  
__Spore Sac__: Increases acid armor effect from 10% to 25%. Acid armor has 90% chance to last a turn longer every turn.  
__Suspicious Looking Tentacle__: Grants a tentacle. For each tentacle, inflicts this.STR/10 damage.  
__Volatile Gelatin__: Whatever move that opponent last played, you play 1-5 times.  
__Worm Scarf__: Becomes immune to attacks for 3 turns. Illegal(20%).  

### __Animated Moves:__
These moves can appear in the movepool during PP Armageddon. They can also very rarely appear in a normal fight, and they add 34 to the move count. You always get caught cheating these moves.  
  
__Boom Loop__: All damage are doubled for 7 turns.  
__Cage / Sacrifice__: Uses the normal and special moves of 5 random gods. Illegal(20%).  
__Cageless__: Grants an extra life. When used, the characted is reset.  
__Dual Boom Loop__: All fighters use their moves for 7 turns, no matter the DEX test results. Always plays.  
__Flag__: Removes all bad status and dying within the next 3 turns will reverse STR with your opponent.  
__Satan Laughing__: Reduces STR of both fighters to 1%.  
__Sign__: Uses all moves except for the animated moves and "Root of Nuisance".  
__Singular Explosion__: Inflicts 1000000000 damage to both players in 5 turns. Using the move again resets the clock.  
__Super Checkpoint__: Saves the current state of the battle. When the battle ends, it will go back to the save state.  
__Triggered__: Transforms one god to Salt King. If the fighter has 3 Salt Kings, the opponent uses the "RootOfNuisance" move.  

### __Rare Moves:__
These moves can appear very rarely at any moment.  
  
__Eye Of Truth__: Generates and plays 3 moves based on your discord ID.  
__Fherla Strawberry Girl__: Both players gets insane amounts of damage (or heal if in christian mode).  
__Melodia Mel__: Activates uwu talk. Other moves can now change how the bot speaks.  
__Punched In The PP__: Inflicts 10 + this.STR/10 damage to yourself and get the same value as DEX. Always passes.  
__sex__: Triggers a boss fight that if beaten, doubles the PP points given by the fight.  

### __Others:__
These moves appear in the movepool only if specific conditions are met.  
  
__punchPP__: Triggers all the fighter's gods regular moves.  
__PUNCHPP__: Triggers all the fighter's gods special moves.  
__Special Ability__: If has a requiem ability, stops time. If has an instrument, uses its powers. If has the PP Harem synergy, uses the Eye of Truth move. If has the House of Atreus stånd, heals 30 HP.  
__PP Colossus__: If fighter has 5 or more status effects, gets both stats multiplied by 10 for one turn. 10 turns cooldown. Always plays.  
__obamahedron__: Both fighters get insane amounts of STR.  
__obamasphere__: Both fighters get insane amounts of DEX.  
__obomba__: Both fighters get damaged the amount of their own STR.  
__espinoze__: espinoze.  
__FriedEspinoza__: FriedEspinoza.  

## ___Gods:___

Each fighter also gets 3 randomly chosen Gods from the Holy Pantheon of PP. Each one of them grants special abilities that are used when using the __punchpp__ (regular) move or the __PUNCHPP__ (special) move. When using one of these 2 moves, you in fact use every regular or special move your Gods bless you with.  
You can also select gods instead of having them randomly chosen, by using the "custom" command.

___- 700IQ:___  
__Regular move:__ Heals half of the total taken damage.  
__Special move:__ Transforms one of the opponent's god to 700IQ. If the opponent only has 700IQ Gods, the fighter wins.  

___- Brenn:___  
__Regular move:__ Adds 5 haemorrhage to the opponent.  
__Special move:__ Gets an extra life.  

___- Chad Brenn:___  
__Regular move:__ Gets a random waifu.  
__Special move:__ Gets the best stats out of the 2 fighters.  

___- Country Music Brenn:___  
__Regular move:__ The Pig buff gets 3 times more efficient.  
__Special move:__ The Opponent gets an Hockey Puck PP.   

___- DickDickSon666:___  
__Regular move:__ +20% of power when chosen by TruffleHistorian / YES move and cancels all the opponent's eldritch god moves. If both fighters have used this move, summons Cthulhu next turn.  
__Special move:__ BigSatan is the only available move until its 1/4 chance to stop.  

___- Fabio:___  
__Regular move:__ Heals 50*[number of turns] STR.  
__Special move:__ For 5 turns, each fighter chose his opponent's move.  

___- Fabulous Toast Man:___  
__Regular move:__ If possible, gets a random new god that's not already in the movepool.  
__Special move:__ Deals this.STR*[number of gods]/10 damage.  

___- Hello There Puds:___  
__Regular move:__ Has [50 + this.STR - opponent.STR] % chance to inflict 100 damage.  
__Special move:__ Gets as much natural DEX as natural STR.  

___- Hermit:___  
__Regular move:__ Gets a random eldritch god every 2 uses.  
__Special move:__ Gets a random Stand ability.  

___- LeprePuds:___  
__Regular move:__ Gets 50% chance not to get caught by the arbitartor for 3 turns, removes bad luck.  
__Special move:__ If negative DEX, get DEX = 0, then get +20 DEX.  

___- Minecraft Villager:___  
__Regular move:__ Gets a new Special Charge in 3 turns.  
__Special move:__ Gets a new Regular Charge in 3 turns.  

___- Mongo:___  
__Regular move:__ Heals 50HP.  
__Special move:__ Can cheat while having 1000 STR or more.  

___- Ranger:___  
__Regular move:__ Use both flex and intimidate.  
__Special move:__ Fire 2 bullets, twice the number of bullets if the enemy is a furry.  

___- Salt King:___  
__Regular move:__ Opponent's bleed damage are 5 times stronger.  
__Special move:__ Steals 1/4 of DEX of the opponent.  

___- STFU Isaac:___  
__Regular move:__ Forces a random person from the server to use the Save move.  
__Special move:__ The opponent's illegal moves will always get caught.  

___- The Man Who made a Monster:___  
__Regular move:__ Heals 3 STR each turns. Effect stacks.  
__Special move:__ In 3 turns, uses the Tank move.  

___- UREGonnaGetWHAT:___  
__Regular move:__ Gets a boner (+50 STR and -20 DEX). Inflicts (this.STR-(this.DEX/2))/5 damage.  
__Special move:__ Both fighters gets a boner. Inflicts STR/2 damage.  

### __Waifus:__

When you get a Weeb PP, you get access to Waifus. They work the exact same way as gods.   

___- Ais:___  
__Regular move:__ Has 33% chance to trigger when attacked. Reduced damage to 50% and inflicts this.STR/10 damage. Do not stacks.  
__Special move:__ Plays the "Sword" move 5 times.

___- Akame:___  
__Regular move:__ Has doubled DEX for this turn and next turn.  
__Special move:__ If manages to hit the opponent this or next turn, places a curse that will kill him at the end of the turn.

___- C.C.:___  
__Regular move:__ Allows to use the PP Colossus move with only 3 status effects, for a 2 times lesser version.  
__Special move:__ Gets 5% chance to possess the enemy every turn.

___- Echidna:___  
__Regular move:__ Next attack will inflict twice the damage.  
__Special move:__ Heals opponent.STR HP.

___- Hu Tao:___  
__Regular move:__ Sacrifices 30% of STR. For 5 turns, your attacks deal 5% of STR more damage, and will inflict 5% of the opponent's STR damage at his next turn.  
__Special move:__ Inflicts this.STR/5 damage, and heals the same amount. If lower STR than your opponent, increase the value by 50%.

___- Jibril:___  
__Regular move:__ If has higher DEX, attacks will also inflict the difference of DEX damage.  
__Special move:__ Inflicts this.STR*5 damage. Loses 90% of STR.

___- Kaguya:___  
__Regular move:__ Gets 10% chance to ignore illegality. Stacks.  
__Special move:__ Opponent has 75% chance not to play his move for 5 turns.  

___- Kurisu:___  
__Regular move:__ +15 DEX for 5 turns. Skips the last turn.  
__Special move:__ Cancels all 5 last taken damage attacks.  

___- Megumin:___  
__Regular move:__ Grants 5 explosion magic points.  
__Special move:__ Grants 3 explosion magic points and inflicts this.STR * [magic points] / 10 damage. Has 0 DEX for the next 3 turns.  

___- Mikasa:___  
__Regular move:__ Gets +50 STR and +10 DEX for 3 turns. Builds up 50 damage.  
__Special move:__ Will now use the moves twice. Stacks with the boomerang.  

___- Priestess:___  
__Regular move:__ Heals 10 STR.  
__Special move:__ Opponent cannot use his gods' powers.  

___- Ryuko:___  
__Regular move:__ Stackable Effect that grants +5% critical hit.  
__Special move:__ Gets +200 STR and +20 DEX. Looses 20 STR per turn. Stops at 40- STR.  

___- Senjougahara:___  
__Regular move:__ Inflict this.STR/10 damage, and add this.STR/10 haemorrhage to the opponent.  
__Special move:__ Opponent loses 20 DEX.  

___- Tohru:___  
__Regular move:__ Triggers Infernal Fireland, allows to play any Infernal Fireland next turn, skips the opponent's next turn.  
__Special move:__ Triggers PP Armageddon, allows to play any PP Armageddon next turn, skips the opponent's next turn.  

___- Zero Two:___  
__Regular move:__ Gets stackable +20STR and +5DEX.  
__Special move:__ Has 8 times 10% chance to inflict STR/10 damage when hit.  

### __Eldritch Ones:__

When you become a PP Expert, you get access to Eldritch Gods. They work the exact same way as gods, except they all have a passive ability, and you cannot have more than one eldritch god.  

___- Ancient Fungus___ _(Demonic Truffle Historian)____:___  
__Regular move:__ Gets a special charge, removes the opponent's charges.  
__Special move:__ Plays 50 random moves.  
___Special Effects:___ Starts with the "eldritch friendly" effect (see the "DickDickSon666" regular move).  

___- Cthulhu___ _(Great Priest of the Outer Gods)____:___  
__Regular move:__ Gets a special charge, and a stackable effect that inflicts 10 damage per turn.  
__Special move:__ Gives the opponent 15 madness stacks (see "The Scythe of Cosmic Chaos" ability).  
___Special Effects:___ Starts with 100 STR and 1 Cthulhu Shield.  

___- D.I.C.K.___ _(Fallen King of PP Punching)____:___  
__Regular move:__ Gets a special charge, overcircumcised and +10DEX.  
__Special move:__ Multiply strength by 10, then uses the move "Punch PP Really Hard".  
___Special Effects:___ Starts with another random god.  

___- Empress Theresa___ _(Eldritch Joan of Arc)____:___  
__Regular move:__ Grants supply drops.  
__Special move:__ Gains +1 DEX every turn.  
___Special Effects:___ Every time an Empress Theresa move is triggered, grants +5 DEX. Summons Wyndoella if used more than 5 times.  

___- Espinoza___ _(Greatest Waifu Stealer)____:___  
__Regular move:__ Steals 10 DEX.  
__Special move:__ Drains 1/3 of the opponent's HP.  
___Special Effects:___ Steals waifus after 30 played moves.  

___- Satan___ _(Lord of Terror)____:___  
__Regular move:__ Gets a special charge, remove all bad status and possess the opponent for 2 turns.  
__Special move:__ Next move will be played 10 times.  
___Special Effects:___ Cannot get possessed by the "Satan" move and plays all 10 "BigSatan" moves.  

___- Time Cube___ _(4 Simultaneous Days Theory)____:___  
__Regular move:__ Skips player turn and forces them to use to use a random move.  
__Special move:__ Stops time for 1 turn.  
___Special Effects:___ Starts with 3 stacks of RedPill addiction.  

### __Gods Synergies:__

___- PP Harem:___  
__[Every Regular Gods, Waifus and Eldritch Gods]__ = Doubles STR and DEX. The SpecialAbility move also triggers the Eye of Truth move.  

___- A Sad Witness:___  
__Espinoza__ + __UREGonnaGetWHAT__ + __STFUIsaac__ = Builds up 10 damage every turn.  

___- Cosmopolitan:___  
__[Any Regular God]__ + __[Any Waifu]__ + __[Any Eldritch God]__ = +5 DEX and +15 STR.  

___- Holy Brenn Trinity:___  
__Brenn__ + __Chad Brenn__ + __Country Music Brenn__ = Grants 5 STR per turn.  

___- Roleplay Group:___  
__Hermit__ + __Salt King__ + __Brenn__ = Acid and Bleed damage are healing instead of damaging.  

___- Unholy Pudding Trinity:___  
__HelloThere Puds__ + __UREGonnaGetWHAT__ + __DickDickSon666__ = Inflicts 5 damage to the opponent every turn.  

___- Avatar of Tz'arkan:___  
__Hermit__ + __Satan__ = +50 STR.  

___- Big Nose:___  
__Minecraft Villager__ + __Espinoza__ = Makes espinoza's moves twice as powerful.  

___- Debilus Team:___  
__Salt King__ + __Brenn__ = Cannot have a negative DEX.  

___- Eldritch Gang:___  
__DickDickSon666__ + __[Any Eldritch God]__ = Has 10% chance for attacks to happen twice.  

___- Extreme Karma:___  
__Leprepuds__ + __Salt King__ = If takes critical damage, next damage will be critical.  

___- Garbage Music Maker:___  
__Brenn__ + __Country Music Brenn__ = The opponent gets +1 haemorrhage per turn.  

___- Guerrier de l'Enfer:___  
__Mongo__ + __Satan__ = Can cheat the "Sword" move.  

___- Infinite Intellect:___  
__700IQ__ + __Time Cube__ = Reverses the use of RootOfNuisance to the opponent (when chosen move).  

___- Master of Time:___  
__Time Cube__ + __Kurisu__ = Doubles time stop durations.  

___- Obvious Tentacle Joke:___  
__Cthulhu__ + __[Any Waifu]__ = Each tentacle attack gives 1 stack of acid.  

___- Ram Ranch:___  
__Fabio__ + __Country Music Brenn__ = Event that plays at the start of the match (won't work if acquired later in the battle). Both fighters starts with boner status effect.  

___- Salt Master:___  
__Salt King__ + __The Man who Made a Monster__ = Drinking salty tears also damage the opponent by the same amount.  

___- Super Predator:___  
__700IQ__ + __Espinoza__ = +10 DEX.  

___- Too Much Dicks:___  
__DickDickSon666__ + __D.I.C.K.__ = Increase direct damage by 10.  

___- Too smart and too powerful:___  
__700IQ__ + __The Man who Made a Monster__ = Never get disqualified when getting caught.  

___- Waifu Body Pillow:___  
__Chad Brenn__ + __[Any Waifu]__ = Direct damage are reduced by 10.  

___- Wild Mage:___  
__Brenn__ + __Cthulhu__ = Gets 10% chance to change the current move by any move.  

___- Yaoi Fan:___  
__Fabio__ + __Fabulous Toast Man__ = Has 10% chance having a gay turn.  

## ___Stånds:___

Stånds are summoned when a fighter performs a specific move combo. When done, the opponent gets a random stånds if he doesn't get one in the same turn, and the duel is now in "Stånd Battle Mode".  
When this occurs, each fighter is now replaced by his Stånd, and only Stånds Moves are available. When a Stånd is killed, the duel switches back to the original fighters. If the opponent's Stånd was killed, the fighter gets 10 Quickening Stacks (See "Brolander" Stånd Move). If a fighter's Stånd is still alive at the end of a fight, he keeps the powers from his Stånd, and his Requiem if he had one.  
Stånds starts with 150 STR and 40 DEX, and each one of them has a specific characteristic.

___- Above the Light:___  
__Summon Combo:__ Satan, BigSatan.  
__Special Effects:__ Heals 1/3 of the damage inflicted.  

___- Beyond The Space, Beyond The Time:___  
__Summon Combo:__ BigSatan, Alert.  
__Special Effects:__ Gets a random synergy every turn.  

___- Black Clouds & Silver Linings:___  
__Summon Combo:__ MookGrenade, Boomerang.  
__Special Effects:__ Starts with 80 STR and an Extra Life. Black Clouds has +50 STR, Silver Linings has +10 DEX.  

___- Concepts of Maths:___  
__Summon Combo:__ RedPill, Perhaps.  
__Special Effects:__ Gets a Quickening Stack every turn (See "Brolander" Stånd Move).  

___- Cybion:___  
__Summon Combo:__ Steel, Perhaps.  
__Special Effects:__ Is immune to negative effects. Has 25% chance to perform a move twice. Has 25% chance to cancel the opponent's move.  

___- Fantasien 1998:___  
__Summon Combo:__ PunchingPPReallyHard, RedPill.  
__Special Effects:__ If lower STR than the opponent, sword moves inflicts opponent.STR - this.STR.  

___- Illud Divinum Insanus:___  
__Summon Combo:__ Flex, YES.  
__Special Effects:__ If the opponent has more DEX than STR, he dies.  

___- Metal Resistance:___  
__Summon Combo:__ Steel, RiotShield.  
__Special Effects:__ Has 25% chance to trigger a waifu regular move when damaged.  

___- Parallel Minds:___  
__Summon Combo:__ Perhaps, Perhaps.  
__Special Effects:__ If both stånds does the same move, gets +15 STR and +5 DEX.  

___- Shadow Gallery:___  
__Summon Combo:__ Satan, RootOfNuisance.  
__Special Effects:__ The fighter who loses the stånd fight uses the RootOfNuisance move and the one who wins gets an extra life.   

___- Somewhere in Time:___  
__Summon Combo:__ MeatBro, Steel.  
__Special Effects:__ Has +5 DEX and all damage are reduced by 10.  

___- Space Metal:___  
__Summon Combo:__ Facehugger, Steel.  
__Special Effects:__ Starts with 5 Quickening Charges and inflicts 2 stacks of acid every attack.  

___- Refuge Denied:___  
__Summon Combo:__ LaughSoul, Bullet.  
__Special Effects:__ When dealing 30 damage or more in one attack, gets +30 STR and +10 DEX.  

___- The Boreal Flame:___  
__Summon Combo:__ Barrel, MeltBro.  
__Special Effects:__ Gets +200 STR and +50 DEX 10 turns after the stånd is being triggered.  

___- The House of Atreus:___  
__Summon Combo:__ God Regular Move, Alert.  
__Special Effects:__ Can use the SpecialAbiilty Move which heals 30 HP.  

___- The Perfect Machine:___  
__Summon Combo:__ Steel, LivingGod.  
__Special Effects:__ Is immune to negative effects. Gets a random ability from other Stånds every turn.  

___- The Scythe of Cosmic Chaos:___  
__Summon Combo:__ Satan, YES.  
__Special Effects:__ Each attack gives the opponent a madness stack. It gives 3% chance per stack to damage itself. Each attack also has 10+[madness stacks]% chance to put the opponent's DEX at 0 for next turn.  

___- The Sham Mirrors:___  
__Summon Combo:__ Satan, Alert.  
__Special Effects:__ Has 25% chance to reflect damage.  

___- Titans of Creation:___  
__Summon Combo:__ Flex, Steel.  
__Special Effects:__ Gets healed instead of damaged for 3 turns. Each successful hit heals 10 HP.  

___- Virus:___  
__Summon Combo:__ MeatBro, RedPill.  
__Special Effects:__ If STR is below or equal to 15, attacks inflicts 100 times the normal damage.  


### __Stånds Moves:__

__Acid Shot__: Opponents gets between 5 and 10 stackable damage and inflicts 10 damage when get hit for 5 turns.  
__AmmoCrate__: Next move will happen 3 times.  
__Brolander__: Stackable effect that grants +3 at all damage and heals and +1 DEX.  
__Eldritch Pudding__: Looses 50 STR. Stackable effect that inflicts 10 damage per turn. Has 10% chance to get the effect 100 times stronger.  
__Freedom__: Removes the opponent's mask.  
__HellDog Head__: Puts on the Intimidation Mask. Opponents gets -20 DEX.  
__Lost Soul__: Inflicts (5+this.STR/10)*[consecutive_uses] damage.  
__Mech__: If ONLY the opponent plays his move, inflicts 50 damage to the opponent.  
__Rage Satan__: Inflicts 20 + this.STR/8 damage.  
__Satan Head__: Puts on the Satan Mask. +50 STR.  
__Satan Hand__: Gets a Requiem Ability for the cost of 10 quickening charges.  
__Satan Skull__: Inflicts 20 + this.STR/8 damage twice. -20 DEX for this turn.  
__Signpost__: Gets +10 DEX, +10 bonus damage to attacks and +15% chance to critical hit.  
__Sword__: If the fighter has more STR than the opponent, inflicts this.STR-opponent.STR damage. If not, inflicts 10 + this.STR/10 damage.  
__Xeno Head__: Puts on the Xeno Mask. +10 DEX.  
__Xenomorph__: Inflicts this.DEX/2 damage.  

### __Requiems:__

Stånds can evolve into a "Requiem" version of itself. This makes the Stånd have +200 STR and +30 DEX as well as having a new random ability. This new ability is triggered when performing the __SpecialAbility move__ that can appear randomly.  
To evolve, one's Stånd must have at least 10 Quickening Charges (see "Brolander" move) and use the "Satan Hand" move.  

Requiem moves always happens, no matter the DEX. Requiem moves have a 5 turns cooldown and add 1000 to the move count.  
When the time stops, damage are delayed, you can't get caught cheating and opponents without a requiem can't choose a move.  

__All Traps on Earth__: Stops time for 5 turns. Gets all other effects (except Iamthemorning and Porcupine Tree).  
__DayDream XI__: Stops time for 3 turns. For the next 3 turns, turn changes effects happen 3 times per turn.  
__Etrange__: Stops time for 1 turn. Makes all the opponent's taken damage happen again twice.  
__Flying Colors__: Stops time for 1 turn. Heals all the fighter's taken damage.  
__Hawkwind__: Stops time for 1 turn. Removes the opponent's extra lives and auto-kills him in 10 turns.  
__Iamthemorning__: Stops time for 3 turns. While time is stopped, the opponent is possessed (see "Satan" move).  
__Majestic__: Stops time for 1 turn. Gets an extra life, that when used will get back to the current state.  
__Porcupine Tree__: Stops time for 10 turns. Cancels all PP Arbitrator messages for 3 turns.  
__Witherfall__: Stops time for 1 turn. The opponent looses his requiem. Gives +10% chance to randomly stop time for 1 turn every turn.  


## ___Events:___

__Infernal Fireland__: Plays when 100 moves or more have been used. Each fighter gets 1000 STR. Grants access to new moves. Also grants access to the SpecialAbility move which allows to trigger your instrument's special powers.  
__PP Armageddon__: Plays when 1 000 moves or more have been used. Each fighter gets 1000000 STR and 200 DEX. Each turn, they loose 5 000 STR. Grants access to new moves.  
__Heat Death of the Universe__: Plays when 10000 moves or more have been used. All duels automatically ends.  

__Christian Game__: Has 10% chance occuring at the beginning of a duel. Game uses christian vocabulary.  
__Root of Nuisance__: Has 5% chance occuring at the beginning of a duel. Boss fights random summon during the fight.  
__Wild Start__: Has 5% chance occuring at the beginning of a duel. Both fighters gets +1000000000 STR.  
__Weeb__: Has 10% chance occuring at the beginning of a duel. Boss fight.  

Other events have 1% chance to play each turn and only one event can occur per turn. Some events can only appear after a number of used moves.  

__Accidental Summoning__ (30+ moves): Someone accidentaly plays Psychodiös on his phone and it summons Satan and the Ancient Fungus.  
__Alternate PP Universe__: Some moves have slightly different effects.  
__Ascension__: Someone accidentaly plays Ascend on his phone and both players become Living Gods.  
__Ascension Requiem__ (100+ moves): Someone accidentaly plays Ascend [EarRape Version] 20k Subscribers Special on his phone and both players gets a Requiem Ability.  
__Bizarre PP Battle__: Both players get a Stånd.  
__Blood Moon__: If someone dies this turn, STR automatically stays at 10 but the remaining damage goes positive in the DEX.  
__Brenn Ejaculates__ (50+ moves): Triggers every other event except boss events.  
__Cthulhu Awakens__ (30+ moves): You have to beat Cthulhu by punching his huge PP in order to save the world. While cthulhu is alive, every direct damage goes to his PP and he attacks randomly one fighter per turn. Both fighters always attack, and they both win if they beat him.  
__Day of the PP Equality__: All moves grants no DEX modifier for this turn.  
__Eldritch Gate__ (1000+ moves): Boss fight against Satan.  
__Free Lives Riot__ (2% chance): Boss fight, desn't end the fight when it's defeated.  
__Gods Birthday Gift__ (10% chance, 10+ moves): Gives a regular priest move charge to both fighters.  
__Gods Christmas Gift__ (3% chances, 25+ moves): Gives a special priest move charge to both fighters.  
__Huge Gay Night__: For this turn, getting damaged increases DEX by 1/10 of the inflicted damage.  
__Ikea Riot__: Boss fight, desn't end the fight when it's defeated.  
__King of Heroes__ (10% chance, 5+ moves): Boss fight against Gilgamesh.  
__Mega Movepool__: 20 random moves are allowed for this turn.  
__Nudist Beach__: Both fighters gets negative effects removed.  
__Obamium__ (1000+ moves): Movepool gives access to 3 more moves: Obamahedron (both players gets random STR), Obamasphere (both players gets random DEX) and Obomba (kills both fighters).  
__Penis Inquisition__: The fighter with the higher STR value gets damaged by STR/10.  
__Punching Neighborhood__ (3% chance): The duel's move count increases every turn.  
__PP-Net Rising__ (10% chance): PP-Net grows more sentient and gets more powers...  
__PP Blessing__ (30+ moves): Every fighter gets every god and every fighting style.  
__PP Enlightenment__: All moves can now be used for this turn. Illegal moves are still illegal.  
__PP Purge__: Illegal moves can now be used freely but the judge can still see you if you use unavailable moves.  
__Root of Nuisance__: Triggers Pudding Blob boss fights throughout the duel.  
__Sexual Confusion__: PPs are now only able to use the confused move for this turn.  
__Tragedy__: Skips a turn.  
__Wyndoella kills Pudding__ (1000+ moves): Ultimate Boss Fight. Only Heat Death of the Universe allows to win.  

## ___Relics:___

Gilgamesh will occasionaly spawn with random relics and attack you. When you beat someone that holds relics, you get them for yourself. Each relic is unique, so only one fighter may have a particular relic in each fight.  
  
__Aeolia__: Grants +1 DEX evey turn.  
__Amogus Plush__: When someone attacks the fighter, they have 50% chance to get a madness stack.  
__Brocas Helm__: Reduces attack damage by 15%.  
__Demon Core__: Reduces the opponent's DEX by 1 after every successful attack.  
__Door Bro License__: When damaging an opponent, has a 25% chance to inflict 50% additional damage.  
__Holy Prepuce__: Has 25% chance to activate every turn. Heals either 10, or the fighter's DEX, whichever the higher number is.  
__Legato__: Grants +10% STR each turn.  
__Nerdy Kiwi__: Has 10% chance to activate every turn, grants a random waifu god.  
__Senjougahara Figure__: Grants the Senjougahara god, and doubles the effect of their faith abilities.  
__Shark Suit__: Grants +10% critical chance, +20 STR and +5 DEX.  
__Ultimate Bleach__: Attacks have 10% chance to make the enemy confused.  

## ___Terrains:___

When a duel starts, it picks a random terrain, each having their own effects.  
  
__Abandoned Island__: Forces a Stånd battle at the start of the duel.  
__Allfaiths Temple__: Increases the odds of getting faith charges.  
__Anime Convention__: Increases the odds of encountering the Weeb boss.  
__Christian Settlement__: Forces christian mode.  
__DIKEA__: Multiples Ikea's Boss HP by 4.  
__Eldritch Cult HQ__: Randomly forces the Alternate PP Universe event.  
__Eldritch Realm__: Triggers PP Armageddon and all damage/heals gets multiplied by 1.5.  
__Espinoza's Palace__: Triggers PP Armageddon and doubles Espinoza's chance to appear.  
__France__: Ending a level with HighFiveBro grants twice the number of PP Points (doesn't stack with Mongo's effect).  
__High School__: Increases the event trigger odds.  
__Infernal Fireland__: Triggers Infernal Fireland.  
__Infinite Space__: Triggers PP Armageddon and increases the odds of Wyndoella to spawn.  
__Ram Ranch__: Triggers the Ram Ranch Synergy.  

## ___Bosses:___

The game features many bosses to fight. During a boss fight, both fighters' moves always pass. Killing a boss grants +1DEX and +30STR for 10 turns.  
  
___- Cthulhu:___  
__Stats:__ 10000 HP, deals 50 damage.  
__Spawn condition:__ "Cthulhu Awakening" Event.  
__Special:__ Both fighter wins when killed.  

___- Espinoza Raid Boss:___  
__Stats:__ 1000000 HP, deals 1000 damage.  
__Spawn condition:__ When a boss dies, it has a low chance to be revealed that it was in fact Espinoza.  
__Special:__ Grants the "Weeb PP" role when defeated, which allows to get waifus.  

___- Free Lives HQ:___  
__Stats:__ 500 HP, deals 20 damage.  
__Spawn condition:__ "Free Lives Riot" Event.  

___- Gilgamesh:___  
__Stats:__ 100+400x HP, deals 10+20x damage.  
__Spawn condition:__ "King of Heroes" Event.  
__Special:__ Spawns with Relics.  

___- Ikea:___  
__Stats:__ 500 HP, deals 40 damage.  
__Spawn condition:__ "Ikea Riot" Event.  

___- Moon Lord:___  
__Stats:__ 500000 HP, deals 2000 damage.  
__Spawn condition:__ "Cthulhu Awakening" Event when there already is a Cthulhu boss fight.  
__Special:__ Grants the "PP Expert" role when defeated, which allows to get eldritch gods, and up to 4 gods instead of 3.  
The "Cthulhu Awakening" Event grants the Moon Lord 500 000 additional HP.  
The "Blood Moon" Event grants the Moon Lord twice the damage for this turn only.  

___- Obamium Espinoza:___  
__Stats:__ 10^10 HP, deals 1000000 damage.  
__Spawn condition:__ If the "Obamium" event has been played, spawn in place of Raid Boss Espinoza.  
__Special:__ Grants the "Weeb PP" role when defeated, which allows to get waifus.  

___- PP Harvester:___  
__Stats:__ 1500 HP, deals 50 damage.  
__Spawn condition:__ "PP Net Rising" Event (step 6).  

___- PP Police:___  
__Stats:__ 750 (1st time) / 2000 (2nd time) HP, deals 30 damage.  
__Spawn condition:__ "PP Net Rising" Event (step 4 & 5).  

___- PP-Net Hive-Mind:___  
__Stats:__ 20000 HP, deals 100 damage.  
__Spawn condition:__ "PP Net Rising" Event (step 8).  
__Special:__ Triggers PP Terminator boss fight when defeated.  

___- PP Terminator:___  
__Stats:__ 1 500 HP, deals 25 damage.  
__Spawn condition:__ When PP-Net Hive-Mind has been defeated.  
__Special:__ Both fighter are in their start-game state.  

___- Pudding Blob:___  
__Stats:__ 10*(number of played moves) HP, deals 2*(number of played moves) damage.  
__Spawn condition:__ "Root of Nuisance" Event.  
__Special:__ Grants the Boss-Killer effect for 3 turns instead of 10.  

___- Satan:___  
__Stats:__ 500000 HP, deals 1000 damage.  
__Spawn condition:__ "Eldritch Gate" Event.  
__Special:__ Each turn, a random fighter gets possessed by his opponent.  
The "Eldritch Gate" Event grants Satan 50 000 additional HP and 100 attack damage.  
Cancel the use of BigSatan during the fight.  
Triggers Satan True Form when defeated.

___- Satan True Form:___  
__Stats:__ 100000000 HP, deals 100000 damage.  
__Spawn condition:__ When Satan is defeated.  
__Special:__ Each turn, a random fighter gets possessed by his opponent.  
The "Eldritch Gate" Event grants Satan True Form 500 000 additional HP and 1 000 attack damage.  
Cancel the use of BigSatan during the fight.  

___- Sex-Starved Mongo:___  
__Stats:__ (Sum of the fighters' STR)*10000 HP, deals 0 damage.  
__Spawn condition:__ "sex" Rare Move.  
__Special:__ When defeated, the fight will grant double the amount of PP Points.  
Does not attack every turn. Instead, plays a random move from the same movepool the players have access to.  

___- Weeb:___  
__Stats:__ 1 HP, deals 30 damage.  
__Spawn condition:__ "Weeb" Event.  

___- Wyndoella:___  
__Stats:__ 10^99 HP, deals 10^99 damage.  
__Spawn condition:__ "Wyndoella kills Pudding" Event.  
__Special:__ Heat Death of the Universe kills Wyndoella, and both fighters win. However, if Wyndoella is killed by any other way, it resurrects.  

## ___Game Progression:___

### __Basic PP Punching:__
PP Level between 0 and 50. The game is limited to its most barebone state - only simple events and terrains can show up, regular moves only.  
The goal of this phase is mainly to learn about how the game operates, and gaining as much PP Points as quickly as possible.  

### __PP Mayhem:__
PP Level at 50 and above. Unlocks most events, terrains, and other mechanics such as gods, stands, infernal fireland, pp armageddon, etc.  
Some other elements are unlocked through higher PP Levels, but no new game mechanic.  
This phase's final boss is Wyndoella, that may only appear if Espinoza and Cthulhu have been beaten by the fighters previously.  

### __Infinite PP Annihilation:__
When two fighters that have previously beaten Wyndoella fight each other, they will trigger world merging. Various random content packs will be added throughout world merges, which use a new stat: AET. The movepool increases in size for each world merged.  

## ___Gungeon Battalion:___

In this content pack, you can gain followers (units), and make them attack your opponent (guns). You can also pray to various shrines to gain buffs, but only one shrine's buff may be active at the same time.  
Using moves from this pack makes the fighters progress in the gungeon, going deeper and deeper through its 6 chambers. Chambers affect which Units moves may appear.  

### __Shrines:__

__Ammo Shrine__: Guns have 10% chance to trigger a second time. Always plays.  
__Angel Shrine__: Decreases STR by 35%, increases Gun moves damage by 25%. Always plays.  
__Beholster Shrine__: Skips the next 6 Guns moves, but uses a random one of those 6 moves every turn. Always plays.  
__Blank Shrine__: Gets 20% chance to ignore the opponent's Guns move. Always plays.  
__Blood Shrine__: Adds +this.haemorrhage to the Battalion Power to all Unit move. Always plays.  
__Challenge Shrine__: Using a Unit move grants +1 DEX. Always plays.  
__Cleanse Shrine__: Adds +this.AET to the Battalion Power to all Unit move. Removes all curse. Always plays.  
__Dice Shrine__: Makes all unit moves have 10% chance to multiply BP by 2. Always plays.  
__Familiar Shrine__: Each unit grants this.BP*0.2 more Battalion Poin. Always plays.  
__Glass Shrine__: Cancels the next Gun move of the opponent. The blessing is removed afterwards. Always plays.  
__Hero Shrine__: Triples the probability to get a jammed unit. Jams the Battalion. Always plays.  
__Junk Shrine__: Allows the Junk move to appear in the movepool. Always plays.  
__Peace Shrine__: Not picking a Gun move when one is available heals the player 35% of STR. Always plays.  
__YV Shrine__: Using a gun move has 10% chance to trigger another random gun move. Always plays.  
  
### __Units:__

__Agonizer__: Grants this.AET+50 Battalion Power. Using a gun move will inflict an additional this.BP/2 damage but removes 50 Battalion Power. Always plays.  
__Bandana Bullet Kin__: Grants this.AET+15+(this.BP*0.2) Battalion Power. Always plays.  
__Bullet Kin__: Grants this.AET+15+(this.BP*0.2) Battalion Power. Always plays.  
__Chain Gunner__: Grants this.AET+90 Battalion Power. Always plays.  
__Chancebulon__: Grants this.AET+50 Battalion Power. Has 10% chance to multiply BP by 2. Always plays.  
__Confirmed__: Grants this.AET+45 Battalion Power. Always plays.  
__Cubulead__: Grants this.AET+19*[number of uses] Battalion Power. Has 50% chance to count as 2 uses. Always plays.  
__Cubulon__: Grants this.AET+30*[number of uses] Battalion Power. Always plays.  
__Gun Nut__: Grants this.AET+100 Battalion Power. Always plays.  
__Gunreaper__: Grants this.AET Battalion Power. Makes using a Gun move grant 5 turns of Killer Adrenaline. Always plays.  
__Killithid__: Grants this.AET+45+[steals 10% of your opponent's BP] Battalion Power. Always plays.  
__Lord Of The Jammed__: Grants this.AET Battalion Power. Makes using a Gun move grant 5 turns of Killer Adrenaline. Always Jammed. Always plays.  
__Muzzle Flare__: Grants this.AET+16 Battalion Power. Makes Gun moves always play. Always plays.  
__Muzzle Wisp__: Grants this.AET+19 Battalion Power. Makes Gun moves always play. Always plays.  
__Phaser Spider__: Grants this.AET+60 Battalion Power. Always plays.  
__Shelleton__: Grants this.AET+78 Battalion Power. Always plays.  
__Skullet__: Grants this.AET+16+(this.BP*0.2) Battalion Power. Always plays.  
__Skullmet__: Grants this.AET+22+(this.BP*0.2) Battalion Power. Always plays.  
__Spectral Gun Nut__: Grants this.AET+54 Battalion Power. Always Jammed. Always plays.  
  
### __Guns:__

__Abyssal Tentacle__: Inflicts this.BP damage to your opponent. +50% damage if jammed.  
__Elimentaler__: Inflicts this.BP damage to your opponent. Encheeses the opponent for 3 turns. Always plays.  
__Dragunfire__: Inflicts this.BP damage to your opponent. Adds this.BP/10 burning stacks to your opponent. Always plays.  
__Face Melter__: Inflicts this.BP damage to your opponent. Adds this.BP/20 haemorrhage to your opponent.  
__High Dragunfire__: Inflicts this.BP damage to your opponent. Adds this.BP/5 burning stacks to your opponent. Always plays.  
__Hyper Light Blaster__: Inflicts this.BP+this.DEX damage to your opponent.  
__Makeshift Cannon__: Inflicts this.BP*3 damage to your opponent. Sets this.BP to 1.  
__Rad Gun__: Inflicts this.BP damage to your opponent. +30% damage if not jammed.  
__Rusty Sidearm__: Inflicts this.BP damage to your opponent. Always plays.  
__Vorpal Gun__: Inflicts this.BP damage to your opponent. Has 20% chance to double damage.  
__Yari Launcher__: Inflicts this.BP damage to your opponent. Removes your opponent's shrine.  
  
### __Other Moves:__

__Gnawed Key__: Appears only in the 3rd chamber, sends both fighters to the Resourceful Rat's Lair (which makes the movepool mostly consist of Gungeon Battalion moves). Always plays.  
__Gun Soul__: When tanks lethal damage, clears all bad status effects and sets natural STR to 35% (70% if also has the Old Knight's Flask) of your opponent's natural STR. Attaining 100% of your opponent's STR at the time grants the effect back. Always plays.  
__Holey Grail__: Gets 50% chance to use a Gun move whenever takes damage from an opponent. Always plays.  
__Junk__: If has the Junk Shrine's Blessing, grants this.AET*2 Battalion Power. Always plays.  
__Lich's Eye Bullets__: Makes synergies require one less God. Always plays.  
__Old Knight's Flask__: Heals 35% of this.STR, flask recharges after 2 turns. Always plays.  
__Partially Eaten Cheese__: Can't be damaged for this turn. Always plays, gets priority.  
__Resourceful Sack__: If the opponent uses a Gun move, steals 10% of the damage and refires it at the next Gun move, encheesing the opponent for 3 turns. Always plays.  
  
### __Bosses:__

___- Advanced Dragun:___  
__Stats:__ 5200 HP, deals 150 damage.  
__Spawn condition:__ When the High Dragun is defeated, if the Rat has been beaten previously.  

___- High Dragun:___  
__Stats:__ 3200 HP, deals 80 damage.  
__Spawn condition:__ End of the fifth chamber.  

___- Lich:___  
__Stats:__ 6500 HP, deals 500 damage.  
__Spawn condition:__ End of the sixth chamber.  

___- Mechanical RAT:___  
__Stats:__ 3515 HP, deals 100 damage.  
__Spawn condition:__ When the Resourceful Rat is defeated.  

___- Punch-Out Rat:___  
__Stats:__ 5000 STR.  
__Spawn condition:__ When the Mechanical Rat is defeated.  
__Special:__ Disables the Gungeon Moves, uses the Punching PP move.  

___- Resourceful RAT:___  
__Stats:__ 1480 HP, deals 70 damage.  
__Spawn condition:__ When the Resourceful Rat is defeated.  


## ___Teyvat Elements:___

This content pack adds a gacha mechanic, allowing you to gain random characters. Each character grants talents. 

### __Moves:__

__Acquaint Fate__: Rolls for a random character. Always plays.  
__Intertwined Fate__: Rolls for a random character. Always plays.  
__Anemo Element__: Recieves this.AET Anemo energy. Always plays.  
__Cryo Element__: Recieves this.AET Cryo energy. Always plays.  
__Dendro Element__: Recieves this.AET Dendro energy. Always plays.  
__Electro Element__: Recieves this.AET Electro energy. Always plays.  
__Geo Element__: Recieves this.AET Geo energy. Always plays.  
__Hydro Element__: Recieves this.AET Hydro energy. Always plays.  
__Pyro Element__: Recieves this.AET Pyro energy. Always plays.  

### __Characters:__

___- Hu Tao:___  
__Guide To Afterlife__: Increases ATK of 3.84% HP for 3 turns. Charged attacks also inflict .  
__Spirit Soother__: If has higher HP than the opponent, deals 303.27% ATK Pyro damage and heals (1-3) times 6.26% of your HP, else deals 379.09% ATK Pyro damage and heals (1-3) times 8.35% of your oponent's HP.  
__Ascension Stat__: Crit Damage.  
__Ascension Passive 1__: When the skill's effect ends, gains 12% Critical Rate for 2 turns.  
__Ascension Passive 2__: When your STR is lower than your opponent's, increases Pyro Damage by 33%.  
  
___- Amber:___  
__Explosive Puppet__: Deals 123.2% ATK Pyro damage in 3 turns.  
__Fiery Rain__: Deals 505.44% ATK Pyro damage.  
__Ascension Stat__: ATK%.  
  
___- Fischl:___  
__Nightrider__: Deals 115.44% ATK Electro damage + 88.8.% ATK Electro damage for 4 turns.  
__Midnight Phantasmagoria__: Deals 208% ATK Electro damage + 88.8.% ATK Electro damage for 4 turns.  
__Ascension Stat__: ATK%.  


### __Resonances:__

TODO.  

## ___Achievements:___

___Chosen by the Fungus:___ Obtain significant power from the Ancient Fungus!  
___Don't Force Love:___ Possess your opponent and force them to high five you!  
___Illegal but Powerful:___ Show your opponent what a good kick is!  
___No Weak Point:___ Survive the hologram move through sheer strength alone!  
___Punch PP:___ Win your first battle!  
___Punch PP Really Hard:___ Beat the game!  
___Unbeatable:___ Resurrect by cranking your hog!  

## ___Commands:___

To use a command, send a message following the template: "(tag the bot) (command) (optional argument)".  
Commands:  
__achievements__: sends a list of all achievements.  
__bible (category)__: sends the bible, or part of it.  
__cheatpanel (category)__: allows you to react to any emote, allowing to cheat every move if you don't have access to the emote. If a cateory is specified, only that category will appear.  
__cheat (emote name)__: reacts this emote for you.  
__custom__: allows you to change your PP fighting style and your gods.  
__duel @someone__: starts a duel against the tagged person.  
__hug @someone__: starts a christian duel against the tagged person.  
__help__: gets a link to the PP Bible.  
__punch @someone__: Sends a PP Punch gif.  
__quit__: abandons the battle.  
__rank (@someone)__: sends your/someone's global rank.  
__ranks (full)__: sends the top 10(500) PP Punchers.  
__react__: same as the cheat command.  
__training__: starts a battle against the bot.  
__tutorial__: starts the tutorial.  