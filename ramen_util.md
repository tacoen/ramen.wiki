# ramen_util

[[Home]] | [[Syntax Index|index]]
---

### [buy](#ramen_util-buy)


*Syntax and default parameters:*

``` python
obj.buy(price)
```

### [coba](#ramen_util-coba)


*Syntax and default parameters:*

``` python
obj.coba(x,a=1,b=2,c=3)
```

### [color_Brighten](#ramen_util-color_brighten)


*Syntax and default parameters:*

``` python
obj.color_Brighten(hex_color,amount=0.2)
```

### [color_Darken](#ramen_util-color_darken)


*Syntax and default parameters:*

``` python
obj.color_Darken(hex_color,ammount=0.2)
```

### [color_random](#ramen_util-color_random)


*Syntax and default parameters:*

``` python
obj.color_random(lo=0,hi=255)
```

### [create_items](#ramen_util-create_items)


*Syntax and default parameters:*

``` python
obj.create_items(inventory,where,prefix,**kwargs)
```

### [cycle](#ramen_util-cycle)


*Syntax and default parameters:*

``` python
obj.cycle(current,list)
```

### [fn_ezy](#ramen_util-fn_ezy)


*Syntax and default parameters:*

``` python
obj.fn_ezy(file,ext=[u'.jpg', u'.png', u'.webp'])
```

Get renpy.loadable [file] base on last-seen [extension-list]
### [fn_files](#ramen_util-fn_files)


*Syntax and default parameters:*

``` python
obj.fn_files(where,key=False)
```

Collect files from [where], and [keyword].
### [fn_getdir](#ramen_util-fn_getdir)


*Syntax and default parameters:*

``` python
obj.fn_getdir()
```

Get the directory of the scripts from renpy.get_filename_line
### [fn_info](#ramen_util-fn_info)


*Syntax and default parameters:*

``` python
obj.fn_info(f)
```

Get and extract the file information of the [file] as dict
### [get_profilepic](#ramen_util-get_profilepic)


*Syntax and default parameters:*

``` python
obj.get_profilepic(whoid,size=(48, 48))
```

### [get_sceneimg](#ramen_util-get_sceneimg)


*Syntax and default parameters:*

``` python
obj.get_sceneimg(condition=None,bgr=None)
```

### [json_file](#ramen_util-json_file)


*Syntax and default parameters:*

``` python
obj.json_file(file)
```

### [json_write](#ramen_util-json_write)


*Syntax and default parameters:*

``` python
obj.json_write(file,data)
```

### [limit](#ramen_util-limit)


*Syntax and default parameters:*

``` python
obj.limit(what,ov,value=1)
```

### [ltoggle](#ramen_util-ltoggle)


*Syntax and default parameters:*

``` python
obj.ltoggle(what)
```

### [nicenaming](#ramen_util-nicenaming)


*Syntax and default parameters:*

``` python
obj.nicenaming(str_strip,name)
```

Turn 'nice_name some' to 'nicenamesome'.
### [notify](#ramen_util-notify)


*Syntax and default parameters:*

``` python
obj.notify(msg,icoram=None)
```

### [random_color](#ramen_util-random_color)


*Syntax and default parameters:*

``` python
obj.random_color(lo=0,hi=255)
```

### [random_int](#ramen_util-random_int)


*Syntax and default parameters:*

``` python
obj.random_int(min=0,max=1,array=False)
```

### [random_of](#ramen_util-random_of)


*Syntax and default parameters:*

``` python
obj.random_of(array)
```

### [random_shuffle](#ramen_util-random_shuffle)


*Syntax and default parameters:*

``` python
obj.random_shuffle(array)
```

### [safecolor_for_bgr](#ramen_util-safecolor_for_bgr)


*Syntax and default parameters:*

``` python
obj.safecolor_for_bgr(hex_color,bgr_hc)
```

### [safeid](#ramen_util-safeid)


*Syntax and default parameters:*

``` python
obj.safeid(id)
```

Strip non-safecharacter for [id].
### [screen_check](#ramen_util-screen_check)


*Syntax and default parameters:*

``` python
obj.screen_check(name)
```

### [screen_hideby](#ramen_util-screen_hideby)


*Syntax and default parameters:*

``` python
obj.screen_hideby(prefix)
```

### [sfx](#ramen_util-sfx)


*Syntax and default parameters:*

``` python
obj.sfx(where,what,play=True,loop=False)
```

### [theme_image](#ramen_util-theme_image)


*Syntax and default parameters:*

``` python
obj.theme_image(where,what)
```

### [toggle](#ramen_util-toggle)


*Syntax and default parameters:*

``` python
obj.toggle(what,sfx=True)
```



---

[[Home]] | [[Syntax Index|index]]