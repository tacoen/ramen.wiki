# Namespace

**From wikipedia**: In computing, a namespace is a set of symbols that are used to organize objects of various kinds, so that these objects may be referred to by name. A namespace ensures that all the identifiers within it have unique names so that they can be easily identified.

### NPC

Say, we create a npc named `Lucy`

#### Scenario 1

You character `lucy` defined anywhere in 'game/'

    +-- lucy.rpy
    +-- lucy/
        +-- 01.webp
        +-- 02.webp
        +-- 03.webp
        +-- sprite/
            +-- d1.webp
            +-- d2.webp
            +-- d3.webp
        +-- expression/
            +-- smile.webp
            +-- frown.webp
            +-- idle.webp
        

#### Scenario 2

You put all npc in `npc/` where `lucy` is:

    +-- npc/
    +-- lucy/
        +-- lucy.rpy
        +-- pose/
            +-- 01.webp
            +-- 02.webp
            +-- 03.webp
        +-- sprite/
            +-- d1.webp
            +-- d2.webp
            +-- d3.webp
        +-- expression/
            +-- smile.webp
            +-- frown.webp
            +-- idle.webp

### Inside your game

``` python
    init -1 python:
        lucy = npc('lucy')
```

See: [[npc]]

In your game/label:

``` python

    label start:
    
        show lucy 01
        lucy "How are you?"
        player "I'm fine."
        lucy @01_smile "I'm glad to hear it. So, you like to swim?"

```
See: [[game-npc]]

### Scenery

Just like [[npc]], both [[npc]] and [[scenery]] class is base on [[ramen_object]] class


---


[[Home]] | [[Class Index|index]] | [[Function|function]] | [[Init level|init_level]]
