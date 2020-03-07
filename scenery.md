[[Home]] | [[index]]

# scenery
Base: [[ramen_object]]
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

obj.mazing(
    floor= [ 'f0','f1' ],
    hs = {            
        way : [ (x,y) , keyfunc, hscode, img ],
        ...
    }
```

| (x,y) | top,left pixel position for the hotspot image | hscode | img |
| ---- | ---- | 
| key/func | map, goto or yours own custom functions |
| hscode | imgname for hotspot |
| img | if imgname is not hscode |

mazing will create `obj.map`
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

[[Home]] | [[index]]