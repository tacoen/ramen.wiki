{:toc}
### [WorldTime](#worldtime)
Ramen use python datetime for it's game. It also support strftime(format) method, to create a string representing the time under the control of an explicit format string. 
        
        ref: https://docs.python.org/2/library/datetime.html

### init

``` python
obj = WorldTime(gamedate=[2016, 1, 18, 9],tword=[u'midnight', u'dusk', u'morning', u'morning', u'noon', u'evening', u'evening', u'night'],sword=[u'dark', u'dark', u'sun1', u'sun2', u'sun2', u'sun3', u'dark', u'dark'],wword=[u'monday', u'tuesday', u'wednesday', u'thrusday', u'friday', u'saturday', u'sunday'])
```

### [adv](#worldtime-adv)

``` python
obj.adv(a=1,block=False)
```

### [adv_day](#worldtime-adv_day)

``` python
obj.adv_day(a=1,block=True)
```

### [next_day](#worldtime-next_day)

``` python
obj.next_day(hour=6,block=True)
```

### [seed](#worldtime-seed)

``` python
obj.seed(diff)
```

### [starttime](#worldtime-starttime)

``` python
obj.starttime(gamedate)
```

### [time_populate](#worldtime-time_populate)

``` python
obj.time_populate()
```

It's called everytime, when [adv][#worldtime-adv], adv_day, or next_day called.

populate the attribute, so we can use it in game.
| object attr | desc |
| :--- | :--- |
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

### [container](#container)
### [setdata](#container-setdata)

``` python
obj.setdata(what,**kwargs)
```


### [event](#event)
### init

``` python
obj = event(id,label,**kwargs)
```

### [is_pass](#event-is_pass)

``` python
obj.is_pass()
```

### [occur](#event-occur)

``` python
obj.occur()
```

### [set_occur](#event-set_occur)

``` python
obj.set_occur(**kwargs)
```

### [set_pass](#event-set_pass)

``` python
obj.set_pass()
```


### [inventory](#inventory)
Base: [[ramen_object]]
### init

``` python
obj = inventory(store,max=24)
```

### [add](#inventory-add)

``` python
obj.add(item)
```

### [drop](#inventory-drop)

``` python
obj.drop(item_id)
```

### [transfer](#inventory-transfer)

``` python
obj.transfer(item_id,store=storage)
```

### [use](#inventory-use)

``` python
obj.use(item_id,who=None)
```


### [item](#item)
Base: [[ramen_object]]
### [icon](#item-icon)

``` python
obj.icon()
```

### [load](#item-load)

``` python
obj.load(id=None,**kwargs)
```


### [npc](#npc)
Base: [[ramen_object]]
### [chat_usingjson](#npc-chat_usingjson)

``` python
obj.chat_usingjson(key=None,use_pose=True,file=None,pose=None)
```

### [create_sideimage](#npc-create_sideimage)

``` python
obj.create_sideimage(img,temp_img,tag)
```

### [define_byfile](#npc-define_byfile)

``` python
obj.define_byfile(main=None)
```

### [dialing](#npc-dialing)

``` python
obj.dialing()
```

### [extend](#npc-extend)

``` python
obj.extend()
```

### [gain](#npc-gain)

``` python
obj.gain(what=None,value=1)
```

### [get_stat](#npc-get_stat)

``` python
obj.get_stat()
```

### [load](#npc-load)

``` python
obj.load(id=None,**kwargs)
```

### [onphone](#npc-onphone)

``` python
obj.onphone(state=False)
```

### [phonein](#npc-phonein)

``` python
obj.phonein(what=label,jl=None,jsonkey=None)
```

### [phoneout](#npc-phoneout)

``` python
obj.phoneout(what=None,jl=None,jsonkey=None)
```

### [play_audio](#npc-play_audio)

``` python
obj.play_audio(name=None)
```

### [play_video](#npc-play_video)

``` python
obj.play_video(name=None,loops=-1)
```

### [set_phonenum](#npc-set_phonenum)

``` python
obj.set_phonenum(fourdig=None)
```

### [set_stat](#npc-set_stat)

``` python
obj.set_stat(**kwargs)
```

### [spriteanim](#npc-spriteanim)

``` python
obj.spriteanim(name=None,list=None,tick=0.25)
```


### [npcrowd](#npcrowd)
Base: [[ramen_object]]
### [load](#npcrowd-load)

``` python
obj.load(id=None,**kwargs)
```

### [makenpc_image](#npcrowd-makenpc_image)

``` python
obj.makenpc_image(who)
```

### [meet](#npcrowd-meet)

``` python
obj.meet(who,label=None,d=None)
```


### [phone](#phone)
Base: [[ramen_object]]
### [hide](#phone-hide)

``` python
obj.hide()
```

### [load](#phone-load)

``` python
obj.load(id=None,**kwargs)
```

### [pickup](#phone-pickup)

``` python
obj.pickup(appname=False)
```


### [player](#player)
Base: [[ramen_object]]
### [banking](#player-banking)

``` python
obj.banking(ammount=0,where=bank,to=cash)
```

### [gain](#player-gain)

``` python
obj.gain(what,value=1)
```

### [load](#player-load)

``` python
obj.load(id=None,**kwargs)
```

### [newname](#player-newname)

``` python
obj.newname(name,lastname)
```

### [pay](#player-pay)

``` python
obj.pay(where,ammount)
```

### [set_limit](#player-set_limit)

``` python
obj.set_limit(key,value=None)
```

see: ramu.limit()

### [ramen_object](#ramen_object)
### init

``` python
obj = ramen_object(id=None,**param)
```

### [files](#ramen_object-files)

``` python
obj.files(key=None,scope=None)
```

set object as files container
### [get_dir](#ramen_object-get_dir)

``` python
obj.get_dir(p=0)
```

### [index](#ramen_object-index)

``` python
obj.index(what,where=None,ext=rpy)
```

### [index_update](#ramen_object-index_update)

``` python
obj.index_update(what=apps,**kwargs)
```

### [load](#ramen_object-load)

``` python
obj.load(id=None,**kwargs)
```

chain for child-class
### [makegallery](#ramen_object-makegallery)

``` python
obj.makegallery(what,where)
```

### [makestyle](#ramen_object-makestyle)

``` python
obj.makestyle(key,val)
```

### [makestyle_area](#ramen_object-makestyle_area)

``` python
obj.makestyle_area(key,val)
```

### [makestyle_hbar](#ramen_object-makestyle_hbar)

``` python
obj.makestyle_hbar(key,val)
```

### [setdata](#ramen_object-setdata)

``` python
obj.setdata(key,**kwargs)
```

set object as data container
### [setdefault](#ramen_object-setdefault)

``` python
obj.setdefault(key,default,param=True)
```

### [ui_set](#ramen_object-ui_set)

``` python
obj.ui_set(noparam=False,**kwargs)
```


### [ramen_util](#ramen_util)
### [buy](#ramen_util-buy)

``` python
obj.buy(price)
```

### [coba](#ramen_util-coba)

``` python
obj.coba(x,a=1,b=2,c=3)
```

### [color_Brighten](#ramen_util-color_brighten)

``` python
obj.color_Brighten(hex_color,amount=0.2)
```

### [color_Darken](#ramen_util-color_darken)

``` python
obj.color_Darken(hex_color,ammount=0.2)
```

### [color_random](#ramen_util-color_random)

``` python
obj.color_random(lo=0,hi=255)
```

### [create_items](#ramen_util-create_items)

``` python
obj.create_items(inventory,where,prefix,**kwargs)
```

### [cycle](#ramen_util-cycle)

``` python
obj.cycle(current,list)
```

### [fn_ezy](#ramen_util-fn_ezy)

``` python
obj.fn_ezy(file,ext=[u'.jpg', u'.png', u'.webp'])
```

Get renpy.loadable [file] base on last-seen [extension-list]
### [fn_files](#ramen_util-fn_files)

``` python
obj.fn_files(where,key=False)
```

Collect files from [where], and [keyword].
### [fn_getdir](#ramen_util-fn_getdir)

``` python
obj.fn_getdir()
```

Get the directory of the scripts from renpy.get_filename_line
### [fn_info](#ramen_util-fn_info)

``` python
obj.fn_info(f)
```

Get and extract the file information of the [file] as dict
### [get_profilepic](#ramen_util-get_profilepic)

``` python
obj.get_profilepic(whoid,size=(48, 48))
```

### [get_sceneimg](#ramen_util-get_sceneimg)

``` python
obj.get_sceneimg(condition=None,bgr=None)
```

### [json_file](#ramen_util-json_file)

``` python
obj.json_file(file)
```

### [json_write](#ramen_util-json_write)

``` python
obj.json_write(file,data)
```

### [limit](#ramen_util-limit)

``` python
obj.limit(what,ov,value=1)
```

### [ltoggle](#ramen_util-ltoggle)

``` python
obj.ltoggle(what)
```

### [nicenaming](#ramen_util-nicenaming)

``` python
obj.nicenaming(str_strip,name)
```

Turn 'nice_name some' to 'nicenamesome'.
### [notify](#ramen_util-notify)

``` python
obj.notify(msg,icoram=None)
```

### [random_color](#ramen_util-random_color)

``` python
obj.random_color(lo=0,hi=255)
```

### [random_int](#ramen_util-random_int)

``` python
obj.random_int(min=0,max=1,array=False)
```

### [random_of](#ramen_util-random_of)

``` python
obj.random_of(array)
```

### [random_shuffle](#ramen_util-random_shuffle)

``` python
obj.random_shuffle(array)
```

### [safecolor_for_bgr](#ramen_util-safecolor_for_bgr)

``` python
obj.safecolor_for_bgr(hex_color,bgr_hc)
```

### [safeid](#ramen_util-safeid)

``` python
obj.safeid(id)
```

Strip non-safecharacter for [id].
### [screen_check](#ramen_util-screen_check)

``` python
obj.screen_check(name)
```

### [screen_hideby](#ramen_util-screen_hideby)

``` python
obj.screen_hideby(prefix)
```

### [sfx](#ramen_util-sfx)

``` python
obj.sfx(where,what,play=True,loop=False)
```

### [theme_image](#ramen_util-theme_image)

``` python
obj.theme_image(where,what)
```

### [toggle](#ramen_util-toggle)

``` python
obj.toggle(what,sfx=True)
```


### [scenery](#scenery)
Base: [[ramen_object]]
### [imagemaping](#scenery-imagemaping)

``` python
obj.imagemaping(floor,bgr=None)
```

### [load](#scenery-load)

``` python
obj.load(id=None,**kwargs)
```

### [mazing](#scenery-mazing)

``` python
obj.mazing(**kwargs)
```

### [random_image](#scenery-random_image)

``` python
obj.random_image(prefix,scope=None)
```

### [scene_call](#scenery-scene_call)

``` python
obj.scene_call(what,id,f,d)
```

### [shortcut](#scenery-shortcut)

``` python
obj.shortcut(id=None,**kwargs)
```


### [shop](#shop)
Base: [[ramen_object]]
### [add](#shop-add)

``` python
obj.add(item)
```

### [buy](#shop-buy)

``` python
obj.buy(item)
```

### [cart](#shop-cart)

``` python
obj.cart(item_id,check=False)
```

### [checkout](#shop-checkout)

``` python
obj.checkout()
```

### [in_rbc](#shop-in_rbc)

``` python
obj.in_rbc(what)
```

### [load](#shop-load)

``` python
obj.load(default=False,**kwargs)
```

### [rbc](#shop-rbc)

``` python
obj.rbc(what,add=True)
```

### [rbc_clear](#shop-rbc_clear)

``` python
obj.rbc_clear()
```

### [sell](#shop-sell)

``` python
obj.sell(item,price,cash=True)
```


### [uiobj](#uiobj)
Base: [[ramen_object]]
### [load](#uiobj-load)

``` python
obj.load(id=None,**kwargs)
```


