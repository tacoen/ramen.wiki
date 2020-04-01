# ramen_util

### color_Brighten

*Syntax and default parameters:*

``` python
obj.color_Brighten(hex_color,amount=0.2)
```

Utilize renpy color.py.

### color_Darken

*Syntax and default parameters:*

``` python
obj.color_Darken(hex_color,ammount=0.2)
```

Utilize renpy color.py.

### color_Invert

*Syntax and default parameters:*

``` python
obj.color_Invert(hex_color)
```

Invert color, #fff -> #000 vice-versa

### color_random

*Syntax and default parameters:*

``` python
obj.color_random(lo=0,hi=255)
```

Color be random.

### create_items

*Syntax and default parameters:*

``` python
obj.create_items(inventory,where,prefix,**kwargs)
```

Mass Create items

``` python
    ramu.create_items(marto,'items','zd_',
        cost=(20,29),
        eatable=True,
        name='Soft Drinks',
        effect=['stat','energy',2]
    )
```

Scan image file from 'items', which has 'zd_' prefix and add the rest item attributes, and put them into `marto` inventory.

### cycle

*Syntax and default parameters:*

``` python
obj.cycle(current,list)
```


### fn_ezy

*Syntax and default parameters:*

``` python
obj.fn_ezy(file,ext=[u'.jpg', u'.png', u'.webp'])
```

Get renpy.loadable [file] base on last-seen [ext] extension-list

### fn_files

*Syntax and default parameters:*

``` python
obj.fn_files(where,key=False)
```

Collect files from [where], and [keyword].

### fn_getdir

*Syntax and default parameters:*

``` python
obj.fn_getdir()
```

Get the directory of the scripts from renpy.get_filename_line

### fn_info

*Syntax and default parameters:*

``` python
obj.fn_info(f)
```

Get and extract the file information of the [file] as dict

f = "e:/yourproject/game/npc/girls_of_90/alpha/lucy smile.png"

| key | mark | example |
| ---- | ---- | ---- |
| file | filename | lucy smile.png |
| name | name | lucy smile |
| ext | extension | png |
| dir  | where the file was | npc/girl_of_90 | "
| path | path | alpha |

### fn_search

*Syntax and default parameters:*

``` python
obj.fn_search(what,where=None,ext=[u'.jpg', u'.png', u'.webp'],wheres=[u'titles', u'theme/titles', u'theme/gui'])
```

Search file[.ext] from where_list. Ramen use RAMEN_GUI_PATHS and RAMEN_SFX_PATHS. Both are defined in theme_define.rpy

``` python
    ppic = ramu.fn_search('profile')
    file = self.fn_search(file, where, ['.ogg', '.mp3', '.wav'], RAMEN_SFX_PATHS)
```

### get_profilepic

*Syntax and default parameters:*

``` python
obj.get_profilepic(whoid,size=(48, 48))
```

Get profile pic of whoid(npc)

### get_sceneimg

*Syntax and default parameters:*

``` python
obj.get_sceneimg(condition=None,bgr=None)
```

Get currently showing scene

### json_file

*Syntax and default parameters:*

``` python
obj.json_file(file)
```


### json_write

*Syntax and default parameters:*

``` python
obj.json_write(file,data)
```


### ltoggle

*Syntax and default parameters:*

``` python
obj.ltoggle(what)
```


### mc_limit

*Syntax and default parameters:*

``` python
obj.mc_limit(what,ov,value=1)
```

Set value base on mc.limit values of it

### mc_pay

*Syntax and default parameters:*

``` python
obj.mc_pay(price)
```

Pay `price` from mc.cash

### nicenaming

*Syntax and default parameters:*

``` python
obj.nicenaming(str_strip,name)
```

Strip 'str_strip' from 'name', and replace '_' as whitespace as title

``` python
    a = ramu.nicenaming('prefix_','prefix_keyword_some')

    >a
    Keyword Some
```

### notify

*Syntax and default parameters:*

``` python
obj.notify(msg,ramen_icon=None)
```

Show 'ingame_notify' with 'msg' and 'ramen_icon'

### random_color

*Syntax and default parameters:*

``` python
obj.random_color(lo=0,hi=255)
```

Color be random.

### random_int

*Syntax and default parameters:*

``` python
obj.random_int(min=0,max=1,array=False)
```

renpy.random.randint made easy.

### random_of

*Syntax and default parameters:*

``` python
obj.random_of(array)
```

renpy.random.randint of array/list.

### random_series

*Syntax and default parameters:*

``` python
obj.random_series(many=5,min=-5,max=5)
```

Return random series of number from min to max for many.

### random_shuffle

*Syntax and default parameters:*

``` python
obj.random_shuffle(array)
```


### safe

*Syntax and default parameters:*

``` python
obj.safe(what,type=image)
```

Safe value, default of type

``` python:
image side thou = ramu.safe( ramu.fn_search('side-thou'), 'image')
```

### safe_id

*Syntax and default parameters:*

``` python
obj.safe_id(id)
```

Strip non-safecharacter for [id].

### safecolor_for_bgr

*Syntax and default parameters:*

``` python
obj.safecolor_for_bgr(hex_color,bgr_hc=#000)
```


### screen_check

*Syntax and default parameters:*

``` python
obj.screen_check(name)
```


### screen_hideby

*Syntax and default parameters:*

``` python
obj.screen_hideby(prefix)
```


### sfx

*Syntax and default parameters:*

``` python
obj.sfx(file,where=None,play=True,loop=False)
```

Play audio file if play is True, return if play is False.

### toggle

*Syntax and default parameters:*

``` python
obj.toggle(what,sfx=True)
```


### unique_id

*Syntax and default parameters:*

``` python
obj.unique_id(prefix=obj)
```

Random generic id base on classname

``` python:
    testobj = ramen_object(keyword='value')

    > testobj.id
    ramen_object_VH98
```

Beware of this kind of object, it's not be in your `renpy store` because it's randomize.
It's there for counter-measuring.

---

Generated by ramendoc()