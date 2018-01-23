# **Welcome to the wiki of [osu!watch](http://osuwatch.pw/)!**
Wiki version relevant for the watcher version 1.1.1 (or newer).

***

## Description  

__osu!watch__ allows you to keep track of your plays in real-time, showing you all the information about your latest scores (and even fails), earned perfomance points and so on.  

_System requirements_: almost any internet browser (IE is not supported). Dunno if it works on Safari, i don't have Mac.  

## Before using

Before tool could track any scores, it will need API key. You can get it by clicking the "API key" letters, right above the entry field.  

Upon clicking the link, you will be redirected to API key creation form.  

If you haven't generated it yet, you will need to do it by filling the forms on the osu! site. If you already have the key generated (for osu!plus plugin for example), just copy it into the entry field on the osu!watch site.   
**Do not try to enter it letter by letter pls, it won't work**.   


## How to track scores  

After entering your API key, your browser will remember it, and you wouldn't need to reenter it again (most likely).  

After that, you can enter your nickname into the field to begin tracking your scores. By the way, you can track not only your profile plays, you can enter the nickname of any player, for example you can track your friend's plays, or Cookiezi's, or even their all at once, by opening multiple browser pages. Thanks to Obama (peppy), [osu!api](https://github.com/ppy/osu-api/wiki) is not binded to exact API key, allowing to receive info about any player without problem.  

As player (who you decided to track) continues to play beatmaps, information about his results will be shown in the recent plays feed, right under his profile on the page.  

In this feed, you can sort received plays, showing only plays that brought you (or someone else) some perfomance points. Button for this filter appears after receiving first tracked play, it located on the header of the play, just to the right of the "recent plays" phrase. You can turn it on and continue playing - in that case, only plays that brought you pp will be shown.  

Profile information is updated automatically, after each play tracked (within 1 second after play or so), relatively to your initial profile statistics. For example: if you were #52000 at global ranking, and after your new score it changed to #5170, it will be glowing green. According to that, losing some ranks will result in red glowing. Global ranking in this example is the only case, when changing the initial statistics downwards will count as "good". Hovering over the changed stats will show you your initial statistics and calculated difference between your initial stats and current.  

By the way, upon inputting your nickname and it's successful check, you will receive url with your unique id on osu! site (`http://osuwatch.pw/?id=7116996` - something like this). After that you can save this url in bookmarks, and you won't need to enter your nickname each time. Pretty good huh.  

Ripple.moe and Gatari servers ARE NOT supported.  
Only osu!standart are currently supported. (other mods are to be developed, donate if you want to see them faster...)  

## "I didn't get something" 🤔   

Certainly, there are some moments that need to be explained, i've personally ran into them when was writing this tool.    

First of all, i'll try to explain some things about PP shown in this tool.    
Peppy's servers are storing info about all of your scores with every combination of mods. Surely you would think (at least i thought so) that the last score sorted by "most pp" criterio, saved in database, should be displayed. Well, wrong.   

Database stores information about scores with each possible mod combination, for example, you have some scores with DT, HDHR, FLPFEZ (hey Ekoro, ExGon) and so on.  
What for, you might ask? Firstly for the leaderboards, based on top scores with exact mod combinations. Also, i believe not so long ago Peppy introduced some pp system and leaderboards tweaks: overall profile pp are affected by the scores with bigger pp impact, while in the leaderboards will be displayed plays with bigger total score. Shortly: bigger total score - put in leaderboards; bigger pp - put in profile pp.  

And here comes the **first nuance**: let's say, you've got a play with cool mods (HDHRFL for example), but you haven't improved over your last DT score (filthy dt farmers). Then, your pp will be displayed with 50% transparency. This means, that you haven't received any pp for that play.  
**Second nuance** occurs when you played a map, but haven't improved since your last play with same mods combination. In that case, there will be "nothing" instead of pp. Think of it, as there are no info on this play in database. Who knows, it might be true.  
**Third nuance** is the simpliest one, you've set a score, improved any older scores with any mod combinations (if they exist), the grats, you're great. PP will be fully visible (without transparency).  
And the **last one**, loved and qualified beatmaps have their own leaderboards and scores are saved in database. Nevertheless, PP for this plays are not calculated by servers (easy to check using osu!plus plugin - instead of pp there will be NaN), and "nothing" will be displayed instead of pp.    

Thoughts about FC term  

I personally believe FC means what it means - Full Combo, that's why if you got FC on any map, it will be shown as FC instead of 1536/1536 for example. I think that's reasonable.

## Security  

To answer the most asked question so far:  
> "Is it legal to use API key on this site?"

Yes. Your API key will be stored on your PC in browser cache. If you'll ever want to enter other API key, you can try doing the following:  

- Clear your browser cache in it's settings.  
- Request another one on osu! site, and then open osu!watch and enter any nickname. Your old API key will be invalid, and you will be asked to enter another one.  
- Manually delete key by opening browser console (`Ctrl+Shift+J` in Google Chrome) and typing: `localStorage.clear();` , this will clear your local storage for key as you already might thought.   

You can check your current API key by typing `localStorage.getItem('APIkey');` in console. Answer will be your key or `null` if it's invalid or doesn't exist.  

If you're still aware of something or just wondering how this works, you can check source code of this tool (good luck doing this tho lol). This thing is for sure open source.  


## Possible problems and solutions

If something doesn't work or lagging or anything in the same vein, you can try turning off your antivirus. Seriously. It's really odd, but anyway this is pretty known problem amongst web-coders.  

Upon sending packets on server, some antiviruses (as well as my NOD 32) could block receiving information. It's pretty rare (could happen if browser window is minimized), sometimes it could block several packets, and then work properly.  

Sometimes, upon logging in, browser can load pretty slowly. Most likely, the problem is on osu! servers side, you should check it's availability through this [link](http://t.co/Lck3xcYbnn).  

## Technical info    

This statement - "This web tool allows you to keep track of your plays in real-time" is a bit simplified in fact, because information from osu! servers can be received only by using ajax-requests (even with long pooling), WebSockets are not supported there. Therefore, i've made a noble decision to not load Peppy's servers. "New scores and plays" requests are received not earlier than after 5 seconds. By that meant, profile stats update interval = 5 seconds.  

It's enough to almost instantly see your gained pp for play, alt-tabbing into your browser. Average refreshing rate is about 2.5 secs, because your play could be set after formulating a request to a server, so let's say so, 2.5 secs is average refreshing rate. Also if request didn't get through (server haven't answered for too long), next request will be also after 5 second delay. More often, it goes through almost instantly, by 300 ms - 1 sec.  

Nevertheless, request received from the server do not bear information about gained pp. It just shows some information about score, beatmap id and time. Using this info, osu!watch is forming another request (is this play is not a fail, no pp for fail suddenly) and waiting for answer. While request from server is not received, you can witness darkened "Loading" instead of information. Upon receiving answer from server, all the sweet info will be processed and displayed to you.  

Average answer time from Peppy's servers are about 1 second. In busy days it could be around 1.5 secs. Europe is lucky, average answer time there is 300-400ms.  

***
## That's all

From time to time this wiki could be updated.  

Thanks for using my service!  
If you would like to appreciate my work, you can support me financially using [PayPal](https://www.paypal.me/vostoksisters/50) or you can message me via pm on [osu profile](https://osu.ppy.sh/u/7116996), I'll just give you my credit card number.  

For this "quality" translation into English, I ask to thank this person: [vad2009](https://osu.ppy.sh/u/vad2009)

## List of people who supported me and the project. **Thank you very much!**  
* Stanislava Malenkova — [2zz](https://osu.ppy.sh/u/8201267)
* [Tanaka Aiko](https://osu.ppy.sh/u/5187234)