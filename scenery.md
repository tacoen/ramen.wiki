# scenery

[[Home]] | [[Syntax Index|index]]
---

Base: [[ramen_object]]

**From wikipedia:** Scenery is that which is used as a setting for a theatrical production. Scenery may be just about anything, from a single chair to an elaborately re-created street, no matter how large or how small, whether the item was custom-made or is the genuine item, appropriated for theatrical use.

See: [[demo-scene.rpy|game-scene]] for full example.

### [imagemaping](#scenery-imagemaping)


*Syntax and default parameters:*

``` python
obj.imagemaping(floor,bgr=None)
```

Create and return imagemap for `scene_mapping` (screen) from `obj.map`

Ref: https://www.renpy.org/doc/html/screens.html#imagemap-statements

The action will be called in using this order 

  - True if label `obj_floor_hscode` exist
  - True if label `obj_hscode` exist
  - True if label `hscode` exist
  - True if label `obj_floor_keyfunc` exist
  - True if label `obj_keyfunc` exist
  - True if label `keyfunc` exist
  - True if label `ramen_scene_keyfunc` exist
  - False
### [load](#scenery-load)


*Syntax and default parameters:*

``` python
obj.load(id=None,**kwargs)
```

### [mazing](#scenery-mazing)


*Syntax and default parameters:*

``` python
obj.mazing(**kwargs)
```

Maze setup for scenery imagemap

| Keyword | Mark |
| ---- | ---- |
| floor | list of imgname for floor scene |
| hs | `ways`: [ (x,y) , keyfunc, hscode, img ] |
| add | `ways`: [ (x,y) , keyfunc, hscode, img ] |

``` python:

mansion = scenery(id='mansion',main='f0')
    
mansion.mazing(
    floor=['f0','f1' ],
    hs = {
        'r1':[(63,228),'goto'],
        'r2':[(655,228),'red_room'],
        'r3':[(909,228),'goto'],
    },

```

| Keyword | Mark |
| ---- | ---- | 
| (x,y) | top,left pixel position for the hotspot image |
| key/func | map, goto or yours own custom functions |
| hscode | imgname for hotspot |
| img | if imgname is not hscode |

`mazing` will create `obj.map`
### [random_image](#scenery-random_image)


*Syntax and default parameters:*

``` python
obj.random_image(prefix,scope=None)
```

### [scene_call](#scenery-scene_call)


*Syntax and default parameters:*

``` python
obj.scene_call(what,id,f,d)
```

See: [[#scenery_imagemaping]]
### [shortcut](#scenery-shortcut)


*Syntax and default parameters:*

``` python
obj.shortcut(id=None,**kwargs)
```



---

[[Home]] | [[Syntax Index|index]]