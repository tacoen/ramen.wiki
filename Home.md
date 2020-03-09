# Ramen

Renpy according me, a modular approach. It is renpy framework to help you creating of visual novell game.

 * a namespace scenery building with conditionswitch
 * a namespace npc building 
 * waypoint location mapping

## Namespace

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

## DRY, Eventually

Don't Repeat Yourself. Branched it eventually.

If you build a some games with renpy, you should be aware of `start`. a special labels where your game start. There is a reason why it named `start` not `home` or `base`, because renpy label was a event, and you start within a event, not a locations. It's programmatically.

Most likely, a non programmer thinks that they should start with locations; and use event as attributes. 
I chat with a story writer, and thats how they got it. 'jump' action was for moving to that locations. and 'call' for calling an events.

```
label lake:
    scene night
    show frog
    "Once upon a time, there is a frog in the lake."
```

When you 'jump lake', you move the story to location lake, and it's always in night.

**Programmatically:**

```
label start:
    scene lake
    show frog
    "[lake.condition], there is a [frog.condition] in the lake."
```

 * create a world
   * use timing system/
   * scene use condition (dark when is night, bright when is midday, etc.)
   * use ambient
 * create a npc
   * conditional pose (uh, a sexy frog at night, lazy frog in the morning.)
   * random routine dialog (she say hi, she greets, she do gossip)
   * facial expression / gesture (happy, inlove, hate)
   * conditional dialog (when it's night, he sleepy)
   * make them little bit smarter (Shit! that frog can read my mind.)
 * evaluate your story 
   * create alternatives for multiple story lines. (what if...)
        
And, thats renpy according me.









## Reference:

 * [[Syntax Index|index]]
 * [[Function List|func]]
 * [[Screens List|screen]]

## Howto:

 * [[How ramen being init|game-init]] 

## Example:

 * [[scene|game-scene]]
 * [[uiobj|game-hud]]
 
---


[[Home]] | [[Syntax Index|index]]
