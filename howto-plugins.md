# Plugins and DLC:

Say we want to make **asset-viewer** plugins for [[ramen|Home]]

``` python
init -197 python:

    RAMEN_DEV = True
    
    RD = {}
    RD.path = ramu.fn_getdir()

init python:

    build.archive("asv", "all")
    build.classify('game/'+RD.path+'/**', 'asv')

```

  1. Build your project
  2. Open it, find 'asv.rpa' inside 'game/'
  3. If your game build in same enviroment, like ramen framework and you consider its **dependency** enough. it will works.

## DLC; extending your game

We love DLC!

In this version (1.0) You could extending a npc, scenery, and events.

### Chapter 1 - Beach

This your original release

```
	+-- chapter1/
	+-- alex_at_beach.rpy
		+ -- beach/
			+ -- scene/
				+ east.jpg
				+ west.jpg
		+ -- alex/
			+ -- pose/
				+ hapy.png
				+ sad.png

```

inside 'alex_at_hotel.rpy':

``` python

init -1 python:
	beach = scenery('beach')
	alex = npc('alex')

label beach:
	show beach east
	"I love beach!" 

```

* alex can pose hapy or sad
* scene location beach
* you could only see east and west on the beach

### DLC: Chapter 2 - Hotel

This is your DLC

```	
	+-- chapter2/
	+-- alex_at_hotel.rpy
		+beach/
			+ -- scene/
				+ south.jpg
				+ north.jpg
		+ -- hotel/
			+ -- scene/
				+ loby.jpg
				+ reception.jpg
		+ -- alex/
			+ -- pose/
				+ angry.png
```

inside 'alex_at_hotel.rpy':

``` python

init -2 python:
	hotel = scenery('hotel')
	alex.extend()
	beach.extend()

label beach_extending:
	show scene beach north
	"Wow, a new hotel is built."

	menu:
		"Nah, I still love beach":
			$ goto('beach','chapter1')

		"Let see the hotel":
			jump hotel

```

* alex can pose hapy, sad, and **angry** 
* scene location beach and **hotel**
* you could also go **north** and **south** in the beach

### Tips

  1. Watch the init level, extending one shall lower than the original one, so renpy could detect them.
  2. Each label can only be extended one time. If label 'beach' has 'beach_extending' it stop there.
  3. `$ goto('beach','chapter1')` is `jump beach` but without checking if there is a 'beach_extending'

A modular approach!

---


[[Home]] | [[Class Index|index]] | [[Function|function]] | [[Init level|init_level]]
