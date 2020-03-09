# ramen_util



[[Home]] | [[Syntax Index|index]] | [[Function|func]]


### buy


*Syntax and default parameters:*

``` python
obj.buy(price)
```



### color_Brighten


*Syntax and default parameters:*

``` python
obj.color_Brighten(hex_color,amount=0.2)
```



### color_Darken


*Syntax and default parameters:*

``` python
obj.color_Darken(hex_color,ammount=0.2)
```



### color_random


*Syntax and default parameters:*

``` python
obj.color_random(lo=0,hi=255)
```



### create_items


*Syntax and default parameters:*

``` python
obj.create_items(inventory,where,prefix,**kwargs)
```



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


### get_profilepic


*Syntax and default parameters:*

``` python
obj.get_profilepic(whoid,size=(48, 48))
```



### get_sceneimg


*Syntax and default parameters:*

``` python
obj.get_sceneimg(condition=None,bgr=None)
```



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



### limit


*Syntax and default parameters:*

``` python
obj.limit(what,ov,value=1)
```



### ltoggle


*Syntax and default parameters:*

``` python
obj.ltoggle(what)
```



### nicenaming


*Syntax and default parameters:*

``` python
obj.nicenaming(str_strip,name)
```

Turn 'nice_name some' to 'nicenamesome'.


### notify


*Syntax and default parameters:*

``` python
obj.notify(msg,icoram=None)
```



### random_color


*Syntax and default parameters:*

``` python
obj.random_color(lo=0,hi=255)
```



### random_int


*Syntax and default parameters:*

``` python
obj.random_int(min=0,max=1,array=False)
```



### random_of


*Syntax and default parameters:*

``` python
obj.random_of(array)
```



### random_shuffle


*Syntax and default parameters:*

``` python
obj.random_shuffle(array)
```



### safecolor_for_bgr


*Syntax and default parameters:*

``` python
obj.safecolor_for_bgr(hex_color,bgr_hc)
```



### safeid


*Syntax and default parameters:*

``` python
obj.safeid(id)
```

Strip non-safecharacter for [id].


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
obj.sfx(where,what,play=True,loop=False)
```



### theme_image


*Syntax and default parameters:*

``` python
obj.theme_image(where,what)
```



### toggle


*Syntax and default parameters:*

``` python
obj.toggle(what,sfx=True)
```



[[Home]] | [[Syntax Index|index]] | [[Function|func]]
