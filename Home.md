{:toc}

## WorldTime
ref: https://docs.python.org/2/library/datetime.html

### WorldTime.__init__

``` python
obj = WorldTime(gamedate=[2016, 1, 18, 9],tword=[u'midnight', u'dusk', u'morning', u'morning', u'noon', u'evening', u'evening', u'night'],sword=[u'dark', u'dark', u'sun1', u'sun2', u'sun2', u'sun3', u'dark', u'dark'],wword=[u'monday', u'tuesday', u'wednesday', u'thrusday', u'friday', u'saturday', u'sunday'])
```

### WorldTime.adv{: name=WorldTime_adv}

``` python
obj.adv(a=1,block=False)
```

### WorldTime.adv_day{: name=WorldTime_adv_day}

``` python
obj.adv_day(a=1,block=True)
```

### WorldTime.next_day{: name=WorldTime_next_day}

``` python
obj.next_day(hour=6,block=True)
```

### WorldTime.seed{: name=WorldTime_seed}

``` python
obj.seed(diff)
```

### WorldTime.starttime{: name=WorldTime_starttime}

``` python
obj.starttime(gamedate)
```

### WorldTime.time_populate{: name=WorldTime_time_populate}

``` python
obj.time_populate()
```



## container
### container.setdata{: name=container_setdata}

``` python
obj.setdata(what,**kwargs)
```



## event
### event.__init__

``` python
obj = event(id,label,**kwargs)
```

### event.is_pass{: name=event_is_pass}

``` python
obj.is_pass()
```

### event.occur{: name=event_occur}

``` python
obj.occur()
```

### event.set_occur{: name=event_set_occur}

``` python
obj.set_occur(**kwargs)
```

### event.set_pass{: name=event_set_pass}

``` python
obj.set_pass()
```



## inventory
Base: [[ramen_object]]
### inventory.__init__

``` python
obj = inventory(store,max=24)
```

### inventory.add{: name=inventory_add}

``` python
obj.add(item)
```

### inventory.drop{: name=inventory_drop}

``` python
obj.drop(item_id)
```

### inventory.transfer{: name=inventory_transfer}

``` python
obj.transfer(item_id,store=storage)
```

### inventory.use{: name=inventory_use}

``` python
obj.use(item_id,who=None)
```



## item
Base: [[ramen_object]]
### item.icon{: name=item_icon}

``` python
obj.icon()
```

### item.load{: name=item_load}

``` python
obj.load(id=None,**kwargs)
```



## npc
Base: [[ramen_object]]
### npc.chat_usingjson{: name=npc_chat_usingjson}

``` python
obj.chat_usingjson(key=None,use_pose=True,file=None,pose=None)
```

### npc.create_sideimage{: name=npc_create_sideimage}

``` python
obj.create_sideimage(img,temp_img,tag)
```

### npc.define_byfile{: name=npc_define_byfile}

``` python
obj.define_byfile(main=None)
```

### npc.dialing{: name=npc_dialing}

``` python
obj.dialing()
```

### npc.extend{: name=npc_extend}

``` python
obj.extend()
```

### npc.gain{: name=npc_gain}

``` python
obj.gain(what=None,value=1)
```

### npc.get_stat{: name=npc_get_stat}

``` python
obj.get_stat()
```

### npc.load{: name=npc_load}

``` python
obj.load(id=None,**kwargs)
```

### npc.onphone{: name=npc_onphone}

``` python
obj.onphone(state=False)
```

### npc.phonein{: name=npc_phonein}

``` python
obj.phonein(what=label,jl=None,jsonkey=None)
```

### npc.phoneout{: name=npc_phoneout}

``` python
obj.phoneout(what=None,jl=None,jsonkey=None)
```

### npc.play_audio{: name=npc_play_audio}

``` python
obj.play_audio(name=None)
```

### npc.play_video{: name=npc_play_video}

``` python
obj.play_video(name=None,loops=-1)
```

### npc.set_phonenum{: name=npc_set_phonenum}

``` python
obj.set_phonenum(fourdig=None)
```

### npc.set_stat{: name=npc_set_stat}

``` python
obj.set_stat(**kwargs)
```

### npc.spriteanim{: name=npc_spriteanim}

``` python
obj.spriteanim(name=None,list=None,tick=0.25)
```



## npcrowd
Base: [[ramen_object]]
### npcrowd.load{: name=npcrowd_load}

``` python
obj.load(id=None,**kwargs)
```

### npcrowd.makenpc_image{: name=npcrowd_makenpc_image}

``` python
obj.makenpc_image(who)
```

### npcrowd.meet{: name=npcrowd_meet}

``` python
obj.meet(who,label=None,d=None)
```



## phone
Base: [[ramen_object]]
### phone.hide{: name=phone_hide}

``` python
obj.hide()
```

### phone.load{: name=phone_load}

``` python
obj.load(id=None,**kwargs)
```

### phone.pickup{: name=phone_pickup}

``` python
obj.pickup(appname=False)
```



## player
Base: [[ramen_object]]
### player.banking{: name=player_banking}

``` python
obj.banking(ammount=0,where=bank,to=cash)
```

### player.gain{: name=player_gain}

``` python
obj.gain(what,value=1)
```

### player.load{: name=player_load}

``` python
obj.load(id=None,**kwargs)
```

### player.newname{: name=player_newname}

``` python
obj.newname(name,lastname)
```

### player.pay{: name=player_pay}

``` python
obj.pay(where,ammount)
```

### player.set_limit{: name=player_set_limit}
see: ramu.limit()

``` python
obj.set_limit(key,value=None)
```



## ramen_object
### ramen_object.__init__

``` python
obj = ramen_object(id=None,**param)
```

### ramen_object.files{: name=ramen_object_files}
set object as files container

``` python
obj.files(key=None,scope=None)
```

### ramen_object.get_dir{: name=ramen_object_get_dir}

``` python
obj.get_dir(p=0)
```

### ramen_object.index{: name=ramen_object_index}

``` python
obj.index(what,where=None,ext=rpy)
```

### ramen_object.index_update{: name=ramen_object_index_update}

``` python
obj.index_update(what=apps,**kwargs)
```

### ramen_object.load{: name=ramen_object_load}
chain for child-class

``` python
obj.load(id=None,**kwargs)
```

### ramen_object.makegallery{: name=ramen_object_makegallery}

``` python
obj.makegallery(what,where)
```

### ramen_object.makestyle{: name=ramen_object_makestyle}

``` python
obj.makestyle(key,val)
```

### ramen_object.makestyle_area{: name=ramen_object_makestyle_area}

``` python
obj.makestyle_area(key,val)
```

### ramen_object.makestyle_hbar{: name=ramen_object_makestyle_hbar}

``` python
obj.makestyle_hbar(key,val)
```

### ramen_object.setdata{: name=ramen_object_setdata}
set object as data container

``` python
obj.setdata(key,**kwargs)
```

### ramen_object.setdefault{: name=ramen_object_setdefault}

``` python
obj.setdefault(key,default,param=True)
```

### ramen_object.ui_set{: name=ramen_object_ui_set}

``` python
obj.ui_set(noparam=False,**kwargs)
```



## ramen_util
### ramen_util.buy{: name=ramen_util_buy}

``` python
obj.buy(price)
```

### ramen_util.coba{: name=ramen_util_coba}

``` python
obj.coba(x,a=1,b=2,c=3)
```

### ramen_util.color_Brighten{: name=ramen_util_color_Brighten}

``` python
obj.color_Brighten(hex_color,amount=0.2)
```

### ramen_util.color_Darken{: name=ramen_util_color_Darken}

``` python
obj.color_Darken(hex_color,ammount=0.2)
```

### ramen_util.color_random{: name=ramen_util_color_random}

``` python
obj.color_random(lo=0,hi=255)
```

### ramen_util.create_items{: name=ramen_util_create_items}

``` python
obj.create_items(inventory,where,prefix,**kwargs)
```

### ramen_util.cycle{: name=ramen_util_cycle}

``` python
obj.cycle(current,list)
```

### ramen_util.fn_ezy{: name=ramen_util_fn_ezy}
Get renpy.loadable [file] base on last-seen [extension-list]

``` python
obj.fn_ezy(file,ext=[u'.jpg', u'.png', u'.webp'])
```

### ramen_util.fn_files{: name=ramen_util_fn_files}
Collect files from [where], and [keyword].

``` python
obj.fn_files(where,key=False)
```

### ramen_util.fn_getdir{: name=ramen_util_fn_getdir}
Get the directory of the scripts from renpy.get_filename_line

``` python
obj.fn_getdir()
```

### ramen_util.fn_info{: name=ramen_util_fn_info}
Get and extract the file information of the [file] as dict

``` python
obj.fn_info(f)
```

### ramen_util.get_profilepic{: name=ramen_util_get_profilepic}

``` python
obj.get_profilepic(whoid,size=(48, 48))
```

### ramen_util.get_sceneimg{: name=ramen_util_get_sceneimg}

``` python
obj.get_sceneimg(condition=None,bgr=None)
```

### ramen_util.json_file{: name=ramen_util_json_file}

``` python
obj.json_file(file)
```

### ramen_util.json_write{: name=ramen_util_json_write}

``` python
obj.json_write(file,data)
```

### ramen_util.limit{: name=ramen_util_limit}

``` python
obj.limit(what,ov,value=1)
```

### ramen_util.ltoggle{: name=ramen_util_ltoggle}

``` python
obj.ltoggle(what)
```

### ramen_util.nicenaming{: name=ramen_util_nicenaming}
Turn 'nice_name some' to 'nicenamesome'.

``` python
obj.nicenaming(str_strip,name)
```

### ramen_util.notify{: name=ramen_util_notify}

``` python
obj.notify(msg,icoram=None)
```

### ramen_util.random_color{: name=ramen_util_random_color}

``` python
obj.random_color(lo=0,hi=255)
```

### ramen_util.random_int{: name=ramen_util_random_int}

``` python
obj.random_int(min=0,max=1,array=False)
```

### ramen_util.random_of{: name=ramen_util_random_of}

``` python
obj.random_of(array)
```

### ramen_util.random_shuffle{: name=ramen_util_random_shuffle}

``` python
obj.random_shuffle(array)
```

### ramen_util.safecolor_for_bgr{: name=ramen_util_safecolor_for_bgr}

``` python
obj.safecolor_for_bgr(hex_color,bgr_hc)
```

### ramen_util.safeid{: name=ramen_util_safeid}
Strip non-safecharacter for [id].

``` python
obj.safeid(id)
```

### ramen_util.screen_check{: name=ramen_util_screen_check}

``` python
obj.screen_check(name)
```

### ramen_util.screen_hideby{: name=ramen_util_screen_hideby}

``` python
obj.screen_hideby(prefix)
```

### ramen_util.sfx{: name=ramen_util_sfx}

``` python
obj.sfx(where,what,play=True,loop=False)
```

### ramen_util.theme_image{: name=ramen_util_theme_image}

``` python
obj.theme_image(where,what)
```

### ramen_util.toggle{: name=ramen_util_toggle}

``` python
obj.toggle(what,sfx=True)
```



## scenery
Base: [[ramen_object]]
### scenery.imagemaping{: name=scenery_imagemaping}

``` python
obj.imagemaping(floor,bgr=None)
```

### scenery.load{: name=scenery_load}

``` python
obj.load(id=None,**kwargs)
```

### scenery.mazing{: name=scenery_mazing}

``` python
obj.mazing(**kwargs)
```

### scenery.random_image{: name=scenery_random_image}

``` python
obj.random_image(prefix,scope=None)
```

### scenery.scene_call{: name=scenery_scene_call}

``` python
obj.scene_call(what,id,f,d)
```

### scenery.shortcut{: name=scenery_shortcut}

``` python
obj.shortcut(id=None,**kwargs)
```



## shop
Base: [[ramen_object]]
### shop.add{: name=shop_add}

``` python
obj.add(item)
```

### shop.buy{: name=shop_buy}

``` python
obj.buy(item)
```

### shop.cart{: name=shop_cart}

``` python
obj.cart(item_id,check=False)
```

### shop.checkout{: name=shop_checkout}

``` python
obj.checkout()
```

### shop.in_rbc{: name=shop_in_rbc}

``` python
obj.in_rbc(what)
```

### shop.load{: name=shop_load}

``` python
obj.load(default=False,**kwargs)
```

### shop.rbc{: name=shop_rbc}

``` python
obj.rbc(what,add=True)
```

### shop.rbc_clear{: name=shop_rbc_clear}

``` python
obj.rbc_clear()
```

### shop.sell{: name=shop_sell}

``` python
obj.sell(item,price,cash=True)
```



## uiobj
Base: [[ramen_object]]
### uiobj.load{: name=uiobj_load}

``` python
obj.load(id=None,**kwargs)
```


