[[Home]] | [[Syntax Index|index]]

# How to make plugins-alike:

Say we want to make **asset-viewer** plugins for [[ramen|Home]]

``` python
init -197 python:

    RAMEN_DEV = True
    
    RD = {}
    RD.path = ramu.fn_getdir()

init python:

    build.archive("asv", "all")
    build.classify('game/'+RD.path+'/**', 'asv')

init -196 python:

```


---
[[Home]] | [[Syntax Index|index]]
