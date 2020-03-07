[[Home]] | [[index]]

# npc

## How to Create a NPC

``` bash
game/joan/joan.rpy
game/joan/pose/smile.jpg
game/joan/pose/sad.jpg
game/joan/pose/bored.jpg
```

Base: [[ramen_object]]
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
Called by init or load.


*Syntax and default parameters:*

``` python
obj.define_byfile(main=None)
```

### [dialing](#npc-dialing)


*Syntax and default parameters:*

``` python
obj.dialing()
```

### [extend](#npc-extend)
Extend the character object.


*Syntax and default parameters:*

``` python
obj.extend()
```

### [gain](#npc-gain)
Set the character stats within its limits


*Syntax and default parameters:*

``` python
obj.gain(what=None,value=1)
```

### [get_stat](#npc-get_stat)
All characters store their stat inside `player`(mc). if its not defined, it will be loaded from `defaults`


*Syntax and default parameters:*

``` python
obj.get_stat()
```

### [load](#npc-load)
`load` is chained to __init__ at parent class

Create a npc object. NPC, Non Player Character. a character of your renpy's visual novel. This will define Character() and its images.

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


*Syntax and default parameters:*

``` python
obj.load(id=None,**kwargs)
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
Set the character stats (dup?)


*Syntax and default parameters:*

``` python
obj.set_stat(**kwargs)
```

### [spriteanim](#npc-spriteanim)


*Syntax and default parameters:*

``` python
obj.spriteanim(name=None,list=None,tick=0.25)
```

[[Home]] | [[index]]