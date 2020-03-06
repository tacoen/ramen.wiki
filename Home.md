{:toc}

## WorldTime
ref: https://docs.python.org/2/library/datetime.html

### WorldTime.__init__

``` python
obj = WorldTime(gamedate=[2016, 1, 18, 9],tword=[u'midnight', u'dusk', u'morning', u'morning', u'noon', u'evening', u'evening', u'night'],sword=[u'dark', u'dark', u'sun1', u'sun2', u'sun2', u'sun3', u'dark', u'dark'],wword=[u'monday', u'tuesday', u'wednesday', u'thrusday', u'friday', u'saturday', u'sunday'])
```

### WorldTime.adv

``` python
obj.adv(a=1,block=False)
```

### WorldTime.adv_day

``` python
obj.adv_day(a=1,block=True)
```

### WorldTime.next_day

``` python
obj.next_day(hour=6,block=True)
```

### WorldTime.seed

``` python
obj.seed(diff)
```

### WorldTime.starttime

``` python
obj.starttime(gamedate)
```

### WorldTime.time_populate

``` python
obj.time_populate()
```



## container
### container.setdata

``` python
obj.setdata(what,**kwargs)
```



## event
### event.__init__

``` python
obj = event(id,label,**kwargs)
```

### event.is_pass

``` python
obj.is_pass()
```

### event.occur

``` python
obj.occur()
```

### event.set_occur

``` python
obj.set_occur(**kwargs)
```

### event.set_pass

``` python
obj.set_pass()
```



## inventory
Base: [[ramen_object]]
### inventory.__init__

``` python
obj = inventory(store,max=24)
```

### inventory.add

``` python
obj.add(item)
```

### inventory.drop

``` python
obj.drop(item_id)
```

### inventory.transfer

``` python
obj.transfer(item_id,store=storage)
```

### inventory.use

``` python
obj.use(item_id,who=None)
```



## item
Base: [[ramen_object]]
### item.icon

``` python
obj.icon()
```

### item.load

``` python
obj.load(id=None,**kwargs)
```



## npc
Base: [[ramen_object]]
### npc.chat_usingjson

``` python
obj.chat_usingjson(key=None,use_pose=True,file=None,pose=None)
```

### npc.create_sideimage

``` python
obj.create_sideimage(img,temp_img,tag)
```

### npc.define_byfile

``` python
obj.define_byfile(main=None)
```

### npc.dialing

``` python
obj.dialing()
```

### npc.extend

``` python
obj.extend()
```

### npc.gain

``` python
obj.gain(what=None,value=1)
```

### npc.get_stat

``` python
obj.get_stat()
```

### npc.load

``` python
obj.load(id=None,**kwargs)
```

### npc.onphone

``` python
obj.onphone(state=False)
```

### npc.phonein

``` python
obj.phonein(what=label,jl=None,jsonkey=None)
```

### npc.phoneout

``` python
obj.phoneout(what=None,jl=None,jsonkey=None)
```

### npc.play_audio

``` python
obj.play_audio(name=None)
```

### npc.play_video

``` python
obj.play_video(name=None,loops=-1)
```

### npc.set_phonenum

``` python
obj.set_phonenum(fourdig=None)
```

### npc.set_stat

``` python
obj.set_stat(**kwargs)
```

### npc.spriteanim

``` python
obj.spriteanim(name=None,list=None,tick=0.25)
```



## npcrowd
Base: [[ramen_object]]
### npcrowd.load

``` python
obj.load(id=None,**kwargs)
```

### npcrowd.makenpc_image

``` python
obj.makenpc_image(who)
```

### npcrowd.meet

``` python
obj.meet(who,label=None,d=None)
```



## phone
Base: [[ramen_object]]
### phone.hide

``` python
obj.hide()
```

### phone.load

``` python
obj.load(id=None,**kwargs)
```

### phone.pickup

``` python
obj.pickup(appname=False)
```



## player
Base: [[ramen_object]]
### player.banking

``` python
obj.banking(ammount=0,where=bank,to=cash)
```

### player.gain

``` python
obj.gain(what,value=1)
```

### player.load

``` python
obj.load(id=None,**kwargs)
```

### player.newname

``` python
obj.newname(name,lastname)
```

### player.pay

``` python
obj.pay(where,ammount)
```

### player.set_limit
see: ramu.limit()

``` python
obj.set_limit(key,value=None)
```



## ramen_object
### ramen_object.__init__

``` python
obj = ramen_object(id=None,**param)
```

### ramen_object.files
set object as files container

``` python
obj.files(key=None,scope=None)
```

### ramen_object.get_dir

``` python
obj.get_dir(p=0)
```

### ramen_object.index

``` python
obj.index(what,where=None,ext=rpy)
```

### ramen_object.index_update

``` python
obj.index_update(what=apps,**kwargs)
```

### ramen_object.load
chain for child-class

``` python
obj.load(id=None,**kwargs)
```

### ramen_object.makegallery

``` python
obj.makegallery(what,where)
```

### ramen_object.makestyle

``` python
obj.makestyle(key,val)
```

### ramen_object.makestyle_area

``` python
obj.makestyle_area(key,val)
```

### ramen_object.makestyle_hbar

``` python
obj.makestyle_hbar(key,val)
```

### ramen_object.setdata
set object as data container

``` python
obj.setdata(key,**kwargs)
```

### ramen_object.setdefault

``` python
obj.setdefault(key,default,param=True)
```

### ramen_object.ui_set

``` python
obj.ui_set(noparam=False,**kwargs)
```



## ramen_util
### ramen_util.buy

``` python
obj.buy(price)
```

### ramen_util.coba

``` python
obj.coba(x,a=1,b=2,c=3)
```

### ramen_util.color_Brighten

``` python
obj.color_Brighten(hex_color,amount=0.2)
```

### ramen_util.color_Darken

``` python
obj.color_Darken(hex_color,ammount=0.2)
```

### ramen_util.color_random

``` python
obj.color_random(lo=0,hi=255)
```

### ramen_util.create_items

``` python
obj.create_items(inventory,where,prefix,**kwargs)
```

### ramen_util.cycle

``` python
obj.cycle(current,list)
```

### ramen_util.fn_ezy
Get renpy.loadable [file] base on last-seen [extension-list]

``` python
obj.fn_ezy(file,ext=[u'.jpg', u'.png', u'.webp'])
```

### ramen_util.fn_files
Collect files from [where], and [keyword].

``` python
obj.fn_files(where,key=False)
```

### ramen_util.fn_getdir
Get the directory of the scripts from renpy.get_filename_line

``` python
obj.fn_getdir()
```

### ramen_util.fn_info
Get and extract the file information of the [file] as dict

``` python
obj.fn_info(f)
```

### ramen_util.get_profilepic

``` python
obj.get_profilepic(whoid,size=(48, 48))
```

### ramen_util.get_sceneimg

``` python
obj.get_sceneimg(condition=None,bgr=None)
```

### ramen_util.json_file

``` python
obj.json_file(file)
```

### ramen_util.json_write

``` python
obj.json_write(file,data)
```

### ramen_util.limit

``` python
obj.limit(what,ov,value=1)
```

### ramen_util.ltoggle

``` python
obj.ltoggle(what)
```

### ramen_util.nicenaming
Turn 'nice_name some' to 'nicenamesome'.

``` python
obj.nicenaming(str_strip,name)
```

### ramen_util.notify

``` python
obj.notify(msg,icoram=None)
```

### ramen_util.random_color

``` python
obj.random_color(lo=0,hi=255)
```

### ramen_util.random_int

``` python
obj.random_int(min=0,max=1,array=False)
```

### ramen_util.random_of

``` python
obj.random_of(array)
```

### ramen_util.random_shuffle

``` python
obj.random_shuffle(array)
```

### ramen_util.safecolor_for_bgr

``` python
obj.safecolor_for_bgr(hex_color,bgr_hc)
```

### ramen_util.safeid
Strip non-safecharacter for [id].

``` python
obj.safeid(id)
```

### ramen_util.screen_check

``` python
obj.screen_check(name)
```

### ramen_util.screen_hideby

``` python
obj.screen_hideby(prefix)
```

### ramen_util.sfx

``` python
obj.sfx(where,what,play=True,loop=False)
```

### ramen_util.theme_image

``` python
obj.theme_image(where,what)
```

### ramen_util.toggle

``` python
obj.toggle(what,sfx=True)
```



## scenery
Base: [[ramen_object]]
### scenery.imagemaping

``` python
obj.imagemaping(floor,bgr=None)
```

### scenery.load

``` python
obj.load(id=None,**kwargs)
```

### scenery.mazing

``` python
obj.mazing(**kwargs)
```

### scenery.random_image

``` python
obj.random_image(prefix,scope=None)
```

### scenery.scene_call

``` python
obj.scene_call(what,id,f,d)
```

### scenery.shortcut

``` python
obj.shortcut(id=None,**kwargs)
```



## shop
Base: [[ramen_object]]
### shop.add

``` python
obj.add(item)
```

### shop.buy

``` python
obj.buy(item)
```

### shop.cart

``` python
obj.cart(item_id,check=False)
```

### shop.checkout

``` python
obj.checkout()
```

### shop.in_rbc

``` python
obj.in_rbc(what)
```

### shop.load

``` python
obj.load(default=False,**kwargs)
```

### shop.rbc

``` python
obj.rbc(what,add=True)
```

### shop.rbc_clear

``` python
obj.rbc_clear()
```

### shop.sell

``` python
obj.sell(item,price,cash=True)
```



## uiobj
Base: [[ramen_object]]
### uiobj.load

``` python
obj.load(id=None,**kwargs)
```


