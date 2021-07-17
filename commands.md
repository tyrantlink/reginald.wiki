## command info format
* command
  * subcommand
    * subsubcommand
      * description
      * arguments
      * example
      * (optional) required permissions
      * (optional) additional information
  
* [8ball](#8ball)
* [activities](#activities)
* [admin](#admin)
  * [ignore](#admin-ignore)
    * [add](#admin-ignore-add)
    * [remove](#admin-ignore-remove)
* [birthday](#birthday)
  * [remove](#birthday-remove)
  * [set](#birthday-set)
  * [setup](#setup)
* [clear](#clear)
  * [activity_cache](#clear-activity_cache)
  * [id_cache](#clear-id_cache)
* [color](#color)
* [config](#config)
  * [bot](#config-bot)
    * [list](#config-bot-list)
    * [set](#config-bot-set)
  * [server](#config-server)
    * [list](#config-server-list)
    * [set](#config-server-set)
  * [user](#config-user)
    * [list](#config-user-list)
    * [set](#config-user-set)
* [crypto](#crypto)
  * [miner](#crypto-miner)
    * [pause](#crypto-miner-pause)
    * [stats](#crypto-miner-stats)
    * [unpause](#crypto-miner-unpause) 
  * [calculate](#crypto-calculate)
  * [exchange](#crypto-exchange)
* [decode](#decode)
* [dev](#dev)
  * [set_serverstarted](#dev-set_serverstarted)
  * [clear_console](#dev-clear_console)
  * [commit](#dev-commit)
  * [fsave](#dev-fsave)
  * [note](#dev-note)
  * [reload_file](#dev-reload_file)
  * [test](#dev-test)
* [encode](#encode)
* [extension](#extension)
  * [load](#extension-load)
  * [reload](#extension-reload)
  * [unload](#extension-unload)
* [get](#get)
  * [data](#get-data)
  * [guildprofile](#get-guildprofile)
  * [userprofile](#get-userprofile)
* [hello](#hello)
* [help](#help)
* [info](#info)
* [issue](#issue)
* [leaderboard](#leaderboard)
  * [sticks](#leaderboard-sticks)
  * [messages](#leaderboard-messages)
* [minecraft](#minecraft)
  * [add_server](#minecraft-add_server)
  * [command](#minecraft-command)
  * [info](#minecraft-info)
  * [list](#minecraft-list)
  * [start](#minecraft-start)
  * [stop](#minecraft-stop)
  * [online](#minecraft-online)
* [ping](#ping)
* [poll](#poll)
* [qotd](#qotd)
  * [setup](#qotd-setup)
* [roll](#roll)
* [shorten](#shorten)
* [stick](#stick)
  * [active](#stick-active)
  * [reroll](#stick-reroll)
  * [setup](#stick-setup)
* [suggest](#suggest)
* [time](#time)
* [timer](#timer)

***

<h1 id='commands'>commands</h1>

<h2 id='8ball'>8ball</h2>

  * ask the magic eight ball a question.
  * \<question:str\>
  * /8ball "am I an example?"

<h2 id='activities'>activities</h2>

  * invite an embedded application to a voice channel
  * \<activity:str\>
  * /activities "YouTube Together"

<h2 id='admin'>admin</h2>

  * <h4 id='admin-ignore'>ignore</h4>

    * <h4 id='admin-ignore-add'>add</h4>

      * add a user to the guild ignore list. same as [ignored](#user-config-option-ignored) except user cannot recieve the talking stick.
      * \<user:user\>
      * /admin ignore add jobama
      * perms: moderator (manage-server)

    * <h4 id='admin-ignore-remove'>remove</h4>

      * remove a user from the guild ignore list
      * \<user:user\>
      * /admin ignore remove jobama
      * perms: moderator (manage-server)

<h2 id='birthday'>birthday</h2>

  * <h4 id='birthday-remove'>remove</h4>
    
    * remove your birthday (you will not recieve a birthday role if a server has it enabled)
    * none
    * /birthday remove

  * <h4 id='birthday-set'>set</h4>

    * set your birthday (your birthday will show on your user profile)
    * \<month:int\> \<day:int\>
    * /birthday set 4 20

  * <h4 id='birthday-setup'>setup</h4>

    * setup auto birthday roles
    * \<announcement channel:channel\> \<role:role\>
    * /birthday setup #birthdays #wasgivenbirththisday

<h2 id='clear'>clear</h2>

  * <h4 id='clear-activity_cache'>activity_cache</h4>
    
    * clear activity invite link cache. only use if you deleted guild invites
    * none
    * /clear activity_cache
    * perms: administrator

  * <h4 id='clear-id_cache'>id_cache</h4>

    * set your birthday (your birthday will show on your user profile)
    * none
    * /clear id_cache
    * perms: bot owner only

<h2 id='color'>color</h2>

  * generate a random color in hex code and RGB
  * none
  * /color

<h2 id='config'>config</h2>

  * <h4 id='config-bot'>bot</h4>

    * <h4 id='config-bot-list'>list</h4>

      * list bot config
      * none
      * /config bot list
      * perms: bot owner only

    * <h4 id='config-bot-set'>set</h4>

      * set bot config
      * \<key:str\> \<value:bool|int\>
      * /config bot set outputToConsole False
      * perms: bot owner only
      * keys
        * <h4 id='bot-config-option-outputToConsole'>outputToConsole</h4>

          * output command usage to console
          * default: True

        * <h4 id='bot-config-option-stickToConsole'>stickToConsole</h4>

          * output talking stick rolls to console
          * default: True

        * <h4 id='bot-config-option-msgToConsole'>msgToConsole</h4>

          * output messages to console
          * default: False

        * <h4 id='bot-config-option-botmsgToConsole'>botmsgToConsole</h4>

          * output messages from bots to console (requires [msgToConsole](bot-config-option-msgToConsole))
          * default: True

        * <h4 id='bot-config-option-godExempt'>godExempt</h4>

          * same as same as [ignored](#user-config-option-ignored) but for bot owner
          * default: True

        * <h4 id='bot-config-option-raiseErrors'>raiseErrors</h4>

          * raise and halt reginald if an error occurs
          * default: True

        * <h4 id='bot-config-option-embedColor'>embedColor</h4>

          * base10 color of embeds (convert hex code to decimal)
          * default: 6946665

        * <h4 id='bot-config-option-extension_loading'>extension_loading</h4>

          * load extensions from the extensions folder
          * default: True

  * <h4 id='config-server'>server</h4>

    * <h4 id='config-server-list'>list</h4>

      * list server config
      * none
      * /config server list
      * perms: moderator (manage-server)

    * <h4 id='config-server-set'>set</h4>

      * set server config
      * \<key:str\> \<value:bool|int\>
      * /config server set enableAutoResponses False
      * perms: administrator
      * keys
        * <h4 id='server-config-option-enableAutoResponses'>enableAutoResponses</h4>

          * enable auto responses. does not disable dadBot
          * default: True

        * <h4 id='server-config-option-enableTalkingStick'>enableTalkingStick</h4>

          * enable talking stick rolling, remember to do [/stick setup](#stick-setup)
          * default: False

        * <h4 id='server-config-option-enableDadBot'>enableDadBot</h4>

          * enable dad bot.
          * default: True

        * <h4 id='server-config-option-enableBirthdays'>enableBirthdays</h4>

          * enable auto birthday role giving, remember to do [/birthday setup](#birthday-setup)
          * default: False

        * <h4 id='server-config-option-enableQOTD'>enableQOTD</h4>

          * enable question of the day, remember to do [/qotd setup](#qotd-setup)
          * default: False

        * <h4 id='server-config-option-enableQuotes'>enableQuotes</h4>

          * enable reginald quotes, currently disabled until I make some.
          * default: False (forced)

        * <h4 id='server-config-option-maxRoll'>maxRoll</h4>

          * set max roll with [/roll](#roll). min/max 0/32768
          * default: 8192

  * <h4 id='config-user'>user</h4>

    * <h4 id='config-user-list'>list</h4>

      * list your user config
      * none
      * /config user list

    * <h4 id='config-user-set'>set</h4>

      * set your user config
      * \<key:str\> \<value:bool\>
      * /config user set ignored False
      * keys
        * <h4 id='user-config-option-ignored'>ignored</h4>

          * have reginald ignore you, just like your parents. dadBot and autoresponses will not response to you. you cannot receive the talking stick with this enabled.
          * default: False

<h2 id='crypto'>crypto</h2>

  * <h4 id='crypto-miner'>miner</h4>
  
    * <h4 id='crypto-miner-pause'>pause</h4>

      * pause the bot owner's zano miner
      * none
      * /crypto miner pause

    * <h4 id='crypto-miner-stats'>stats</h4>

      * get the stats of the bot owner's zano miner
      * none
      * /crypto miner stats

    * <h4 id='crypto-miner-unpause'>unpause</h4>

      * unpause the bot owner's zano miner
      * none
      * /crypto miner unpause

  * <h4 id='crypto-calculate'>calculate</h4>

    * calculate mining preformance of crypto
    * \<currency:str\> \<hashrate:float\> \<holdings:float\>
    * /crypto calculate zano 69 420
    * currencies
      * zano

  * <h4 id='crypto-exchange'>exchange</h4>

    * get prices of cryptocurrency in usd
    * \<coin:str\> [amount:float]
    * /crypto exchange bitcoin 69

<h2 id='decode'>decode</h2>

  * decode various encryption algorithms
  * \<message:str\> \<algorithm:str\> [arg:str] [passphrase:str] [hidden:bool]
  * /decode dGhpcyBpcyBhbiBlbmNvZGVkIHBw base64
  * algorithms
    * <h4 id='decode-algorithm-option-base64'>base64</h4>

      * decode base64
      * arg use: none

    * <h4 id='decode-algorithm-option-caesar_cipher'>caesar cipher</h4>

      * decode a caesar cipher
      * arg use: shift count (default: 7)

<h2 id='dev'>dev</h2>

  * <h4 id='dev-set_serverstarted'>set_serverstarted</h4>

    * set minecraft's server_started variable
    * \<value:bool\>
    * /dev set_serverstarted True
    * bot owner only
  
  * <h4 id='dev-clear_console'>clear_console</h4>

    * clear console
    * none
    * /dev clear_console
    * bot owner only
  
  * <h4 id='dev-commit'>commit</h4>

    * push a commit to set change-log channel
    * \<title:str\> [features:str] [fixes:str] [notes:str] [test:bool] [newversion:bool]
    * /dev commit "new things" "added beans" "fixed weans" "expect eeans soon!"
    * bot owner only
  
  * <h4 id='dev-fsave'>fsave</h4>

    * force-save all or one save file
    * [file:str]
    * /dev fsave users
    * bot owner only
  
  * <h4 id='dev-note'>note</h4>

    * add a note to notes.txt
    * \<note:str\>
    * /dev note "remember to google how babies are made."
    * bot owner only
  
  * <h4 id='dev-reload_file'>set_serverstarted</h4>

    * reload a save file
    * \<file:str\> [save:bool]
    * /dev servers False
    * bot owner only
  
  * <h4 id='dev-test'>test</h4>

    * test command, uses change frequently
    * variable
    * /dev test \<args\>
    * bot owner only
  
<h2 id='encode'>encode</h2>

  * encode various encryption algorithms
  * \<message:str\> \<algorithm:str\> [arg:str] [passphrase:str] [hidden:bool]
  * /encode "this is a test encode" base64
  * algorithms
    * <h4 id='encode-algorithm-option-base64'>base64</h4>

      * encode base64
      * arg use: none

    * <h4 id='encode-algorithm-option-caesar_cipher'>caesar cipher</h4>

      * encode a caesar cipher
      * arg use: shift count (default: 7)

<h2 id='extension'>extension</h2>

  * <h4 id='extension-load'>load</h4>

    * load an extension
    * \<extension:str\>
    * /extension load devTools
    * bot owner only

  * <h4 id='extension-reload'>reload</h4>

    * reload an extension
    * \<extension:str\>
    * /extension reload devTools
    * bot owner only

  * <h4 id='extension-unload'>unload</h4>

    * unload an extension
    * \<extension:str\>
    * /extension unload devTools
    * bot owner only

<h2 id='get'>get</h2>

  * <h4 id='get-data'>data</h4>

    * request your user data
    * none
    * /get data

  * <h4 id='get-guildprofile'>guildprofile</h4>

    * get the profile of a guild
    * [guild_id:int]
    * /get guildprofile 844127424526680084

  * <h4 id='get-userprofile'>userprofile</h4>

    * get a user profile
    * [user:user]
    * /get userprofile 839398546217893898

<h2 id='hello'>hello</h2>

  * say hello to reginald
  * none
  * /hello

<h2 id='help'>help</h2>

  * get a link to this page
  * none
  * /help

<h2 id='info'>info</h2>

  * get info on reginald
  * none
  * /info

<h2 id='issue'>issue</h2>

  * submit an issue with reginald
  * \<issue:str\> \<details:str\>
  * /issue "reginald command error" "command used"

<h2 id='leaderboard'>leaderboard</h2>

  * <h4 id='leaderboard-sticks'>sticks</h4>

    * list talking stick leaderboard
    * none
    * /leaderboard sticks


  * <h4 id='leaderboard-messages'>messages</h4>

    * list message count leaderboard
    * none
    * /leaderboard sticks

<h2 id='minecraft'>minecraft</h2>

  * <h4 id='minecraft-add_server'>add_server</h4>

    * add a server to reginald's database
    * \<name:str\> \<ip:str\> \<version:str\> [modpack:str] [modpack_url:str]
    * /minecraft add_server "PO3" mc.nutt.dev 1.12.2 "Project Ozone 3" https://www.curseforge.com/minecraft/modpacks/project-ozone-3-a-new-way-forward/download?client=y
    * moderator (manage-server)
    * custom servers cannot be started remotely by reginald (yet)

  * <h4 id='minecraft-command'>command</h4>

    * run a command on a minecraft server
    * \<command:str\>
    * /minecraft command "ban joe"
    * administrator

  * <h4 id='minecraft-info'>info</h4>

    * get info on minecraft server
    * \<server:str\>
    * /minecraft info PO3
  
  * <h4 id='minecraft-list'>list</h4>

    * lists all minecraft servers
    * none
    * /minecraft list

  * <h4 id='minecraft-start'>start</h4>

    * start a minecraft server
    * \<server:str\>
    * /minecraft start PO3

  * <h4 id='minecraft-stop'>stop</h4>

    * stop current minecraft server
    * \<force:bool\>
    * /minecraft stop True
    * force requires administrator

  * <h4 id='minecraft-online'>online</h4>

    * get list of online players
    * none
    * /minecraft online

<h2 id='ping'>ping</h2>

  * ping reginald
  * none
  * /ping

<h2 id='poll'>poll</h2>

  * run a poll
  * \<title:str\> \<description:str\> \<optiona:str\> \<optionb:str\> [optionc:str] [optiond:str] [other:channel]
  * /poll "what do" "what is be do?" "it" "bidoof?" "urmom" "my mom" #general
  * moderator (manage-server)

<h2 id='qotd'>qotd</h2>

  * <h4 id='qotd-setup'>setup</h4>

    * setup question of the day
    * \<channel:channel\>
    * /qotd setup #qotd
    * moderator (manage-server)

<h2 id='roll'>roll</h2>

  * roll a die
  * \<dice:int\> \<sides:int\> \<modifier:int\>
  * /roll 69 420 34

<h2 id='shorten'>shorten</h2>

  * shorten a link with s.nutt.dev
  * \<url:str\> \<name:str\> [path:str]
  * /shorten https://www.youtube.com/watch?v=dQw4w9WgXcQ NotARickRoll NotARickRoll

<h2 id='stick'>stick</h2>

  * <h4 id='stick-active'>active</h4>

    * list active members
    * none
    * /stick active

  * <h4 id='stick-reroll'>reroll</h4>

    * force reroll the talking stick
    * none
    * /stick reroll
    * administrator

  * <h4 id='stick-setup'>setup</h4>

    * setup the talking stick
    * \<role:role\> \<channel:channel\>
    * /stick setup @talking_stick #talking-stick
    * administrator

<h2 id='suggest'>suggest</h2>

  * suggest something for reginald
  * \<suggestion:str\> \<details:str\>
  * /suggest "add beans" "make reginald dispense beans"

<h2 id='time'>time</h2>

  * reginald can tell time
  * none
  * /time

<h2 id='timer'>timer</h2>

  * reginald can tell time
  * \<label:str\> \<time:int\> \<unit:str\>
  * /time "cook people" 2 hour(s)