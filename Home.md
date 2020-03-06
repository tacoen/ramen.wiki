## WorldTime

        ref: https://docs.python.org/2/library/datetime.html
        
### adv

``` python
WorldTime.adv(a=1,block=False)
```

### adv_day

``` python
WorldTime.adv_day(a=1,block=True)
```

### next_day

``` python
WorldTime.next_day(hour=6,block=True)
```

### seed

``` python
WorldTime.seed(diff)
```

### starttime

``` python
WorldTime.starttime(gamedate)
```

### time_populate

``` python
WorldTime.time_populate()
```


## container
### setdata

``` python
container.setdata(what,**kwargs)
```


## event
### is_pass

``` python
event.is_pass()
```

### occur

``` python
event.occur()
```

### set_occur

``` python
event.set_occur(**kwargs)
```

### set_pass

``` python
event.set_pass()
```


## inventory
Base: [[ramen_object]]
### add

``` python
inventory.add(item)
```

### drop

``` python
inventory.drop(item_id)
```

### files
### get_dir
### index
### index_update
### load
### makegallery
### makestyle
### makestyle_area
### makestyle_hbar
### setdata
### setdefault
### transfer

``` python
inventory.transfer(item_id,store=storage)
```

### ui_set
### use

``` python
inventory.use(item_id,who=None)
```


## item
Base: [[ramen_object]]
### files
### get_dir
### icon

``` python
item.icon()
```

### index
### index_update
### load

``` python
item.load(id=None,**kwargs)
```

### makegallery
### makestyle
### makestyle_area
### makestyle_hbar
### setdata
### setdefault
### ui_set

## npc
Base: [[ramen_object]]
### chat_usingjson

``` python
npc.chat_usingjson(key=None,use_pose=True,file=None,pose=None)
```

### create_sideimage

``` python
npc.create_sideimage(img,temp_img,tag)
```

### define_byfile

``` python
npc.define_byfile(main=None)
```

### dialing

``` python
npc.dialing()
```

### extend

``` python
npc.extend()
```

### files
### gain

``` python
npc.gain(what=None,value=1)
```

### get_dir
### get_stat

``` python
npc.get_stat()
```

### index
### index_update
### load

``` python
npc.load(id=None,**kwargs)
```

### makegallery
### makestyle
### makestyle_area
### makestyle_hbar
### onphone

``` python
npc.onphone(state=False)
```

### phonein

``` python
npc.phonein(what=label,jl=None,jsonkey=None)
```

### phoneout

``` python
npc.phoneout(what=None,jl=None,jsonkey=None)
```

### play_audio

``` python
npc.play_audio(name=None)
```

### play_video

``` python
npc.play_video(name=None,loops=-1)
```

### set_phonenum

``` python
npc.set_phonenum(fourdig=None)
```

### set_stat

``` python
npc.set_stat(**kwargs)
```

### setdata
### setdefault
### spriteanim

``` python
npc.spriteanim(name=None,list=None,tick=0.25)
```

### ui_set

## npcrowd
Base: [[ramen_object]]
### files
### get_dir
### index
### index_update
### load

``` python
npcrowd.load(id=None,**kwargs)
```

### makegallery
### makenpc_image

``` python
npcrowd.makenpc_image(who)
```

### makestyle
### makestyle_area
### makestyle_hbar
### meet

``` python
npcrowd.meet(who,label=None,d=None)
```

### setdata
### setdefault
### ui_set

## phone
Base: [[ramen_object]]
### files
### get_dir
### hide

``` python
phone.hide()
```

### index
### index_update
### load

``` python
phone.load(id=None,**kwargs)
```

### makegallery
### makestyle
### makestyle_area
### makestyle_hbar
### pickup

``` python
phone.pickup(appname=False)
```

### setdata
### setdefault
### ui_set

## player
Base: [[ramen_object]]
### banking

``` python
player.banking(ammount=0,where=bank,to=cash)
```

### files
### gain

``` python
player.gain(what,value=1)
```

### get_dir
### index
### index_update
### load

``` python
player.load(id=None,**kwargs)
```

### makegallery
### makestyle
### makestyle_area
### makestyle_hbar
### newname

``` python
player.newname(name,lastname)
```

### pay

``` python
player.pay(where,ammount)
```

### set_limit
see: ramu.limit()

``` python
player.set_limit(key,value=None)
```

### setdata
### setdefault
### ui_set

## ramen_object
### files
set object as files container

``` python
ramen_object.files(key=None,scope=None)
```

### get_dir

``` python
ramen_object.get_dir(p=0)
```

### index

``` python
ramen_object.index(what,where=None,ext=rpy)
```

### index_update

``` python
ramen_object.index_update(what=apps,**kwargs)
```

### load
chain for child-class

``` python
ramen_object.load(id=None,**kwargs)
```

### makegallery

``` python
ramen_object.makegallery(what,where)
```

### makestyle

``` python
ramen_object.makestyle(key,val)
```

### makestyle_area

``` python
ramen_object.makestyle_area(key,val)
```

### makestyle_hbar

``` python
ramen_object.makestyle_hbar(key,val)
```

### setdata
set object as data container

``` python
ramen_object.setdata(key,**kwargs)
```

### setdefault

``` python
ramen_object.setdefault(key,default,param=True)
```

### ui_set

``` python
ramen_object.ui_set(noparam=False,**kwargs)
```


## ramen_util
### buy

``` python
ramen_util.buy(price)
```

### coba

``` python
ramen_util.coba(x,a=1,b=2,c=3)
```

### color_Brighten

``` python
ramen_util.color_Brighten(hex_color,amount=0.2)
```

### color_Darken

``` python
ramen_util.color_Darken(hex_color,ammount=0.2)
```

### color_random

``` python
ramen_util.color_random(lo=0,hi=255)
```

### create_items

``` python
ramen_util.create_items(inventory,where,prefix,**kwargs)
```

### cycle

``` python
ramen_util.cycle(current,list)
```

### fn_ezy
Get renpy.loadable [file] base on last-seen [extension-list]

``` python
ramen_util.fn_ezy(file,ext=[u'.jpg', u'.png', u'.webp'])
```

### fn_files
Collect files from [where], and [keyword].

``` python
ramen_util.fn_files(where,key=False)
```

### fn_getdir
Get the directory of the scripts from renpy.get_filename_line

``` python
ramen_util.fn_getdir()
```

### fn_info
Get and extract the file information of the [file] as dict

``` python
ramen_util.fn_info(f)
```

### get_profilepic

``` python
ramen_util.get_profilepic(whoid,size=(48, 48))
```

### get_sceneimg

``` python
ramen_util.get_sceneimg(condition=None,bgr=None)
```

### json_file

``` python
ramen_util.json_file(file)
```

### json_write

``` python
ramen_util.json_write(file,data)
```

### limit

``` python
ramen_util.limit(what,ov,value=1)
```

### ltoggle

``` python
ramen_util.ltoggle(what)
```

### nicenaming
Turn 'nice_name some' to 'nicenamesome'.

``` python
ramen_util.nicenaming(str_strip,name)
```

### notify

``` python
ramen_util.notify(msg,icoram=None)
```

### random_color

``` python
ramen_util.random_color(lo=0,hi=255)
```

### random_int

``` python
ramen_util.random_int(min=0,max=1,array=False)
```

### random_of

``` python
ramen_util.random_of(array)
```

### random_shuffle

``` python
ramen_util.random_shuffle(array)
```

### safecolor_for_bgr

``` python
ramen_util.safecolor_for_bgr(hex_color,bgr_hc)
```

### safeid
Strip non-safecharacter for [id].

``` python
ramen_util.safeid(id)
```

### screen_check

``` python
ramen_util.screen_check(name)
```

### screen_hideby

``` python
ramen_util.screen_hideby(prefix)
```

### sfx

``` python
ramen_util.sfx(where,what,play=True,loop=False)
```

### theme_image

``` python
ramen_util.theme_image(where,what)
```

### toggle

``` python
ramen_util.toggle(what,sfx=True)
```


## scenery
Base: [[ramen_object]]
### files
### get_dir
### imagemaping

``` python
scenery.imagemaping(floor,bgr=None)
```

### index
### index_update
### load

``` python
scenery.load(id=None,**kwargs)
```

### makegallery
### makestyle
### makestyle_area
### makestyle_hbar
### mazing

``` python
scenery.mazing(**kwargs)
```

### random_image

``` python
scenery.random_image(prefix,scope=None)
```

### scene_call

``` python
scenery.scene_call(what,id,f,d)
```

### setdata
### setdefault
### shortcut

``` python
scenery.shortcut(id=None,**kwargs)
```

### ui_set

## shop
Base: [[ramen_object]]
### add

``` python
shop.add(item)
```

### buy

``` python
shop.buy(item)
```

### cart

``` python
shop.cart(item_id,check=False)
```

### checkout

``` python
shop.checkout()
```

### files
### get_dir
### in_rbc

``` python
shop.in_rbc(what)
```

### index
### index_update
### load

``` python
shop.load(default=False,**kwargs)
```

### makegallery
### makestyle
### makestyle_area
### makestyle_hbar
### rbc

``` python
shop.rbc(what,add=True)
```

### rbc_clear

``` python
shop.rbc_clear()
```

### sell

``` python
shop.sell(item,price,cash=True)
```

### setdata
### setdefault
### ui_set

## uiobj
Base: [[ramen_object]]
### files
### get_dir
### index
### index_update
### load

``` python
uiobj.load(id=None,**kwargs)
```

### makegallery
### makestyle
### makestyle_area
### makestyle_hbar
### setdata
### setdefault
### ui_set

