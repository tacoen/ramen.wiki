# Ramen

Renpy according me, a modular approach. It is renpy framework to help you creating of visual novell game.

 * a namespace scenery building with conditionswitch
 * a namespace npc building 
 * ...

## Namespace

**From wikipedia**: In computing, a namespace is a set of symbols that are used to organize objects of various kinds, so that these objects may be referred to by name. A namespace ensures that all the identifiers within it have unique names so that they can be easily identified.

Say, we create a npc named `Lucy`

<table><td><td>

### Scenario 1

You character `lucy` defined anywhere in 'game/'

.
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
        
</td><td>        

### Scenario 2

You put all npc in npc/

.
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


</td></tr></table>


``` python
    init -1 python:
        lucy = npc('lucy')

```

In your game/label:

``` python

    label start:
    
        show lucy 01
        lucy "How are you?"
        player "I'm fine."
        lucy @01_smile "I'm glad to hear it. So, you like to swim?"

```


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
