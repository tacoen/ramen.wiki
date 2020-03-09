# DRY, Eventually

Don't Repeat Yourself. Branched it eventually.

If you build a some games with renpy, you should be aware of `start`. a special labels where your game start. There is a reason why it named `start` not `home` or `base`, because renpy label was a event, and you start within a event, not a locations. It's programmatically.

Most likely, a non programmer thinks that they should start with locations; and use event as attributes. 
I chat with a story writer, and thats how they got it. 'jump' action was for moving to that locations. and 'call' for calling an events.

```
label start:
	jump lake
	
label lake:
    scene night
    show frog
    "Once upon a time, there is a frog in the lake."

label lake2:
    scene noon
    show frog
    "there is a frog in the lake."

```
When you 'jump lake', you move the story to location lake, and it's always in night.
And, thats the most 'popular' way to write a renpy. Let's doit programmatically.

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

---


[[Home]] | [[Class Index|index]] | [[Function|function]] | [[Init level|init_level]]
