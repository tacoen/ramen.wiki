# npc
Base: [[ramen_object]]

Create a npc object. NPC, Non Player Character. a character of your renpy's visual novel.

## How to Create a NPC

### Namespace

``` bash
. mia.rpy
+ -- /sprite/
     +-- s0.png
     +-- s1.png
     +-- s2.png
     +-- s3.png
     +-- s4.png
+-- /pose/
     +-- smile.jpg
     +-- sad.jpg
     +-- bored.jpg
+-- audio/
+-- video/
+-- expression/
```

### python code

``` python
mia = npc('mia',name='Mia',lastname='Oranama')
mia.spriteanim('dance',('s0','s1','s3','s4','s3'),(0.25,1,1,1,1))
mia.set_phonenum()
mia.gain('love',10)
```

### renpy

``` python
show mia smile
mia 'Shall we dance?'
show mia dance
```


### by_expression

*Syntax and default parameters:*

``` python
obj.by_expression(pose,xy=(0, 0))
```

``` python:
    tina.by_expression('hs',(70,125))
```

* tina.expression.keys() = [ 'happy', 'sad' ]
* create: `tina hs_happy`, `tina hs_sad` 

See: [[#expressa]], [[#express]]

### chat_usingjson

*Syntax and default parameters:*

``` python
obj.chat_usingjson(key=None,use_pose=False,file=chat,pose=None)
```

Start a dialog using JSON file. 

``` python
$ monica.chat_usingjson(None,True,'daily','standing')
```

### create_sideimage

*Syntax and default parameters:*

``` python
obj.create_sideimage(img,temp_img,tag)
```


### define_byfile

*Syntax and default parameters:*

``` python
obj.define_byfile(main=None)
```

Called by init or load. Define everything in `namespaces`

### dialing

*Syntax and default parameters:*

``` python
obj.dialing()
```


### express

*Syntax and default parameters:*

``` python
obj.express(xy,expimg=None)
```

Put Expression to your NPC, inside the game. Using 'screens'.

``` python
init python:
    tina = npc('tina')

label start:
    show tina standing
    $ tina.express( (70,125), 'smile')
```

* 'tina standing' was the template, a faceless image
* (70,125) is (x,y) pos relative to the image
* the size and ATL will be retrieved from 'tina standing'
* use `None` to remove/hide it: `$ tina.express(None)`
* the list of expressions in on `tina.expression`

### expressa

*Syntax and default parameters:*

``` python
obj.expressa(atag,xy,expimg=None)
```

Put Expression to your NPC, inside the game. by compose them.

Also See: [[#express]]

### extend

*Syntax and default parameters:*

``` python
obj.extend()
```

Extend the character object.

### gain

*Syntax and default parameters:*

``` python
obj.gain(what=None,value=1)
```

Set the character stats within its limits

### get_stat

*Syntax and default parameters:*

``` python
obj.get_stat()
```

All characters store their stat inside `player`(mc). if its not defined, it will be loaded from `defaults`

### load

*Syntax and default parameters:*

``` python
obj.load(id=None,**kwargs)
```

`load` is chained to __init__ at parent class

Define Character() and its images.

``` python
joan = npc('joan', name='Joana', lastname='Hurry', callname='An')
```

kwargs:

| keyword | argument/value |
| ---- | ---- |
| color | Color for character name in dialog. hexcolor or will be randomize |
| wcolor | Color for character text in dialog, hexcolor or will be `#d0d0d0` |
| name | Character name of will retrieve from id, textag: [joan.name] |
| callname | Character call name of will retrieve from name, textag: [joan.callname] |
| lastname | Character last name or will be empty string, textag: [joan.lastname]. `fullname` will be name + lastname |
| gender | just a value, realy! |

in label:

``` python
show joan hi
joan "Hi, everyone! My name is [joan.name]."
```

### onphone

*Syntax and default parameters:*

``` python
obj.onphone(state=False)
```


### phonein

*Syntax and default parameters:*

``` python
obj.phonein(what=label,jl=None,jsonkey=None)
```


### phoneout

*Syntax and default parameters:*

``` python
obj.phoneout(what=None,jl=None,jsonkey=None)
```


### play_audio

*Syntax and default parameters:*

``` python
obj.play_audio(name=None)
```


### play_video

*Syntax and default parameters:*

``` python
obj.play_video(name=None,loops=-1)
```


### set_phonenum

*Syntax and default parameters:*

``` python
obj.set_phonenum(fourdig=None)
```


### set_stat

*Syntax and default parameters:*

``` python
obj.set_stat(**kwargs)
```

Set the character stats (dup?)

### spriteanim

*Syntax and default parameters:*

``` python
obj.spriteanim(name=None,list=None,tick=0.25)
```


---

