>#Boxing Premium WIKI

>##Main
First of all. Thank you for buying the premium version of the Boxing plugin. It helps a lot!

The aim of this plugin is to allow players to box 1 on 1 with/without advantages settling any arguments they may have. While also having the ability to turn it into an arena game.
  
>##Commands
  
There are a few commands to Boxing PL. To help you out they're listed below!
  
1 Command: /BoxI - Description: Invite a player to box - Permission: Boxing.BoxI  
2 Command: /BoxA - Description: Accept a players invite to box - Permission: Boxing.BoxA  
3 Command: /BoxToggle - Description: Allow/Disallow players to invite you to box - Permission: Boxing.BoxToggle   
4 Command: /Boxing - Description: Brings up the help page - Permission: NONE  
5 Command: /BoxStats - Description: See your own stats in boxing - Permission: NONE  
6 Command: /BoxOStats - Description: See someone else's stats in boxing - Permission: Boxing.BoxOStats  
  
>##Setting Up

The plugin is extreamly easy to set up. Simply download the jar file and place it into your plugins folder on your server. Once this is done restart and go into the newly generated folder saying 'Boxing' and check the config file to make any changes you may want to do.

>##Config File
The config file upon being generated should look like this

`player1health: 60`  
`player2health: 60`  
`player1Particles: Effect.CLOUD //Disabled - Particles will still show`  
`player2Particles: Effect.CLOUD //Disabled - Particles will still show`  
`MatchLength: 30`  
`/: MatchLength is in seconds`  
`DuringGamePotionEffects: 'false'`  
`Alloetting: true`  
  
Feel free to change any of these  to your leisure.  
    
After a few matches however the config will change to something like this:  
  
`player1health: 60`  
`player2health: 60`  
`player1Particles: Effect.CLOUD //Disabled - Particles will still show`  
`player2Particles: Effect.CLOUD //Disabled - Particles will still show`  
`MatchLength: 30`  
`/: MatchLength is in seconds`  
`DuringGamePotionEffects: 'false'`  
`AllowBetting: true`  
`Players:`  
  `(UUID):`  
    `Wins: 2`  
    `Loses: 2`  
  
Don't worry. The config can still be edited. Even the stats ;)

Any questions or bugs. Feel free to make a ticket. Right here:
[https://github.com/navy12333/Boxing-Premium/issues](https://github.com/navy12333/Boxing-Premium/issues)