# npc

[[Home]] | [[Syntax Index|index]]
---

Base: [[ramen_object]]

Create a npc object. NPC, Non Player Character. a character of your renpy's visual novel. 

## How to Create a NPC

### Namespace

``` bash
game/mia/mia.rpy
game/mia/sprite/s0.png
game/mia/sprite/s1.png
game/mia/sprite/s2.png
game/mia/sprite/s3.png
game/mia/sprite/s4.png
game/mia/pose/smile.jpg
game/mia/pose/sad.jpg
game/mia/pose/bored.jpg
game/mia/audio/
game/mia/video/
game/mia/part/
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

### [chat_usingjson](#npc-chat_usingjson)


*Syntax and default parameters:*

``` python
obj.chat_usingjson(key=None,use_pose=True,file=None,pose=None)
```

### [create_sideimage](#npc-create_sideimage)


*Syntax and default parameters:*

``` python
obj.create_sideimage(img,temp_img,tag)
```

### [define_byfile](#npc-define_byfile)


*Syntax and default parameters:*

``` python
obj.define_byfile(main=None)
```

Called by init or load.
### [dialing](#npc-dialing)


*Syntax and default parameters:*

``` python
obj.dialing()
```

### [extend](#npc-extend)


*Syntax and default parameters:*

``` python
obj.extend()
```

Extend the character object.
### [gain](#npc-gain)


*Syntax and default parameters:*

``` python
obj.gain(what=None,value=1)
```

Set the character stats within its limits
### [get_stat](#npc-get_stat)


*Syntax and default parameters:*

``` python
obj.get_stat()
```

All characters store their stat inside `player`(mc). if its not defined, it will be loaded from `defaults`
### [load](#npc-load)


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
### [onphone](#npc-onphone)


*Syntax and default parameters:*

``` python
obj.onphone(state=False)
```

### [phonein](#npc-phonein)


*Syntax and default parameters:*

``` python
obj.phonein(what=label,jl=None,jsonkey=None)
```

### [phoneout](#npc-phoneout)


*Syntax and default parameters:*

``` python
obj.phoneout(what=None,jl=None,jsonkey=None)
```

### [play_audio](#npc-play_audio)


*Syntax and default parameters:*

``` python
obj.play_audio(name=None)
```

### [play_video](#npc-play_video)


*Syntax and default parameters:*

``` python
obj.play_video(name=None,loops=-1)
```

### [set_phonenum](#npc-set_phonenum)


*Syntax and default parameters:*

``` python
obj.set_phonenum(fourdig=None)
```

### [set_stat](#npc-set_stat)


*Syntax and default parameters:*

``` python
obj.set_stat(**kwargs)
```

Set the character stats (dup?)
### [spriteanim](#npc-spriteanim)


*Syntax and default parameters:*

``` python
obj.spriteanim(name=None,list=None,tick=0.25)
```



---

[[Home]] | [[Syntax Index|index]]