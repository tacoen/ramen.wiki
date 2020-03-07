# WorldTime

[[Home]] | [[Syntax Index|index]]
---


Ramen use python datetime for it's game. It also support strftime(format) method, to create a string representing the time under the control of an explicit format string. 

``` python
wo = WorldTime(
    [2050, 1, 1, 8],
    ['midnight', 'dusk', 'morning', 'noon', 'evening', 'night'],
    ['dark', 'east', 'mid', 'west', 'dark']
)        
```

* Create a WorldTime object `wo`, Set the time to 8:00 at 1 January 2050.
* Set 'midnight', 'dusk', 'morning', 'noon', 'evening', 'night' as daytime
* Set 'dark', 'east', 'mid', 'west', 'dark' as sun time

See: [[scenery]] 

Ref: https://docs.python.org/2/library/datetime.html

### init


*Syntax and default parameters:*

``` python
obj = WorldTime(gamedate=[2016, 1, 18, 9],tword=[u'midnight', u'dusk', u'morning', u'morning', u'noon', u'evening', u'evening', u'night'],sword=[u'dark', u'dark', u'sun1', u'sun2', u'sun2', u'sun3', u'dark', u'dark'],wword=[u'monday', u'tuesday', u'wednesday', u'thrusday', u'friday', u'saturday', u'sunday'])
```

### [adv](#worldtime-adv)


*Syntax and default parameters:*

``` python
obj.adv(a=1,block=False)
```

advance `a` hour(s), for half hours: `obj.adv(0.5)`. For 15 minuets: `obj.adv(0.25)`. To reverse the time, `obj.adv(-1)` also can be used, but beware.
### [adv_day](#worldtime-adv_day)


*Syntax and default parameters:*

``` python
obj.adv_day(a=1,block=True)
```

advance `a` day(s), equal `obj.adv(a x 24)`
### [next_day](#worldtime-next_day)


*Syntax and default parameters:*

``` python
obj.next_day(hour=6,block=True)
```

advance to `hour` at next day. let python do the math.
### [seed](#worldtime-seed)


*Syntax and default parameters:*

``` python
obj.seed(diff)
```

get time seed, aka. time sync. mostly when restore/load saved game
### [starttime](#worldtime-starttime)


*Syntax and default parameters:*

``` python
obj.starttime(gamedate)
```

### [time_populate](#worldtime-time_populate)


*Syntax and default parameters:*

``` python
obj.time_populate()
```

It's called everytime, when `adv`, `adv_day`, or `next_day` called.

populate the attribute, so we can use it in game.


| object attr | desc |
| --- | --- |
| python_weekday | strftime("%A") =  Friday | 
| python_month | strftime("%B") = March | 
| weekday | just like python_weekday, but lowercase | 
| daypart | int() of day part, base on  the length of `tword` list | 
| daytime | str() name of day part = Morning | 
| sun | int() of sun time, base on  the length of `sword` list | 
| suntime | str() name of sun time = sun1 | 
| greet | current greets of time, using the length of `greets` list | 
| diff | the diferents of current time and game-start time, for game progress | 
| diff_sec | diff in seconds | 
| date | strftime("%d %B %Y"), current date of game time | 
| clock | strftime("%H:%M"), current clock of game time | 
| hour | current hour of game time | 
| cond | 'sword' + 'tword' list used mostly in renpy's conditionswitch | 
| dayplay | the day of your game time | 
| cycle | day of dayplay in 25 days, 2 cycle is 50 |


---

[[Home]] | [[Syntax Index|index]]