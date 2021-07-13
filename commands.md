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
* [info](#info)
* [issue](#issue)
* [leaderboard](#leaderboard)
  * [sticks](#leaderboard-sticks)
  * [messages](#leaderboard-messages)
* [minecraft](#minecraft)
  * [add_server](#minecraft-add_server)
  * [command](#minecraft-command)
  * [info](#minecraft-info)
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
  * args: \<question:str\>
  * /8ball "am I an example?"

<h2 id='activities'>activities</h2>

  * invite an embedded application to a voice channel
  * args: \<activity:str\>
  * /activities "YouTube Together"

<h2 id='admin'>admin</h2>

  * <h4 id='admin-ignore'>ignore</h4>

    * <h4 id='admin-ignore-add'>add</h4>

      * add a user to the guild ignore list. same as [ignored](#user-config-option-ignored) except user cannot recieve the talking stick.
      * args: \<user:user\>
      * /admin ignore add jobama
      * perms: moderator (manage-server)

    * <h4 id='admin-ignore-remove'>remove</h4>

      * remove a user from the guild ignore list
      * args: \<user:user\>
      * /admin ignore remove jobama
      * perms: moderator (manage-server)

<h2 id='birthday'>birthday</h2>

  * <h4 id='birthday-remove'>remove</h4>
    
    * remove your birthday (you will not recieve a birthday role if a server has it enabled)
    * args: none
    * /birthday remove

  * <h4 id='birthday-set'>set</h4>

    * set your birthday (your birthday will show on your user profile)
    * args: \<month:int\> \<day:int\>
    * /birthday set 4 20

  * <h4 id='birthday-setup'>setup</h4>

    * setup auto birthday roles
    * args: \<announcement channel:channel\> \<role:role\>
    * /birthday setup #birthdays #wasgivenbirththisday

<h2 id='clear'>clear</h2>

  * <h4 id='clear-activity_cache'>activity_cache</h4>
    
    * clear activity invite link cache. only use if you deleted guild invites
    * args: none
    * /clear activity_cache
    * perms: administrator

  * <h4 id='clear-id_cache'>id_cache</h4>

    * set your birthday (your birthday will show on your user profile)
    * args: none
    * /clear id_cache
    * perms: bot owner only

<h2 id='color'>color</h2>

  * generate a random color in hex code and RGB
  * args: none
  * /color

<h2 id='config'>config</h2>

  * <h4 id='config-bot'>bot</h4>

    * <h4 id='config-bot-list'>list</h4>

      * list bot config
      * args: none
      * /config bot list
      * perms: bot owner only

    * <h4 id='config-bot-set'>set</h4>

      * set bot config
      * args: \<key:str\> \<value:bool|int\>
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
      * args: none
      * /config server list
      * perms: moderator (manage-server)

    * <h4 id='config-server-set'>set</h4>

      * set server config
      * args: \<key:str\> \<value:bool|int\>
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
      * args: none
      * /config user list

    * <h4 id='config-user-set'>set</h4>

      * set your user config
      * args: \<key:str\> \<value:bool\>
      * /config user set ignored False
      * keys
        * <h4 id='user-config-option-ignored'>ignored</h4>

          * have reginald ignore you, just like your parents. dadBot and autoresponses will not response to you.
          * default: False

<h2 id='crypto'>crypto</h2>