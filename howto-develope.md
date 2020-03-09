
# Developing with ramen

Let say you renpy working dir is '\myrenpy'

## 1. Create a ramen

```
$ cd myrenpy
$ mkdir ramen
$ cd ramen
$ mkdir game
$ cd game
$ git clone https://github.com/tacoen/ramen.git

```

After this step you will see 'ramen' inside your renpy launcher. You should restart the launcher.

## 2. Create your project using renpy launcher, let said we call it "ladymoo"; a visual novel of lady who moo. :)

Inside that project ('\myrenpy\ladymoo\game'), make a softlink to ramen

windows:
```
$ cd \myrenpy\ladymoo
$ mklink -D ramen \myrenpy\ramen\game\ramen
$ mklink -D theme \myrenpy\ramen\game\theme
$ mklink -D asset \myrenpy\ramen\game\asset

```

linux:
```
$ cd \myrenpy\ladymoo
$ ln -s ramen \myrenpy\ramen\game\ramen
$ ln -s theme \myrenpy\ramen\game\theme
$ ln -s asset \myrenpy\ramen\game\asset

```

`theme` and `asset` are optional

Now you shall see:

	+-- ladymoo/
		+-- game/
			+ -- ramen/
			+ -- theme/
			+ -- asset/

Along with the file that came from renpy launcher.

If you use 'theme`, please delete 'screen.rpy' and 'gui.rpy', which now inside 'theme/'

Please copy 'define.rpy' from 'ramen/' which you need to nuts and bolts your ramen's base game.
 

That's it.

## 3. Updating ramen

When you need to update your ramen clone.

```
$ cd ramen/game
$ git pull origin master

```


---


[[Home]] | [[Class Index|index]] | [[Function|function]] | [[Init level|init_level]]
