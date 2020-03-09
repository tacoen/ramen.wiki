# Game Init

## Init level

For them who are new in python and renpy. This is important.

| before level | Remark |
| ---- | ---- |
| -200 | Python libraries, ramen |
| -100 | Define container, store, vars, playes |
| -10  | Games functions, npc, inventory  |
| -2 | Player |
| -1 | renpy gui, screens, options |
| 0 | game script |

 * You can't create a `npc` before -200, because `npc` class is at -100.
 * `npc` use `ramen_object` as superclass, which at -200 (actually at -204)
 * You can create `npc` from -99 to 0. Unless its require something that should defined bellow its init number
 * If you dig the renpy source-code you shall find that renpy use < -1000 as their init level.

See: [Ramen Init Level|init_level], which created by ramendoc()

ref: https://www.renpy.org/dev-doc/html/python.html#init-offset-statement

## Game Defined

**From  `game/ramen/100-define.rpy`:**

``` python
init -200 python:

    ramu = ramen_util()
    RAMEN_PATH = ramu.fn_getdir()
    _ramen_container = object()
    rbc = container()
    rbc.diff = 0
    rbc.doom = 0
    rbc.cycle = True

init -100 python:
    quick_menu = False
    rbc.anon_name = "She"

    def ramen_nosideimage(tag, argument):
        return ""

    ...

init -99 python:
    config.self_closing_custom_text_tags["noside"] = ramen_nosideimage

    ...

init -2:
    define config.layers = ['master', 'transient', 'ambient', 'screens', 'above-screens', 'overlay', 'interface']
    default _ramen_container = _ramen_container
    default mc = mc

    ...
```

 * ramen start at -200, [[ramen_util]] and [[container]] defined before that level.
 * `_ramen_container` defined as built-in storeable.object for controls, progress, dan multipurpose container that will be used shorthanded by `rbc` and its "converted" into renpy storable with `default _ramen_container = _ramen_container` at renpy init level -2

## Player

**From `game/define.rpy`:**

``` python

init -99 python:

    wo=WorldTime([2020,1,18,8])

    mc=player(
        score=0,
        level=0,
        cash=200,
    )

    ...
    
    mc.pref= {}

```

So, Everything defined in init level, was not mean to be renpy a storeable, Its there untill you `define` or make it `default` in renpy. Modify or define them in after the game start(in `label`) make them storeable.

* `mc=player()` on python init level -99
* `default mc = mc` on renpy init level -2
* In `label` after gamestart, you could use `$ mc.score += 100` to rewarding player with score, and it will be save.


---


[[Home]] | [[Class Index|index]] | [[Function|function]] | [[Init level|init_level]]
