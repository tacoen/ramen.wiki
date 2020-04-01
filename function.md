# Function

#### Mouse
File: `game/ramen/200-etc.rpy`

  Get Mouse pos, return (x,y)

#### MouseMove
File: `game/ramen/200-etc.rpy`

  :doc: other_action

Move the mouse pointer to `x`, `y`. If the device does not have a mouse
pointer or _preferences.mouse_move is False, this does nothing.

`duration`
    The time it will take to perform the move, in seconds. During
    this time, the mouse may be unresponsive.

#### Move
File: `game/ramen/200-etc.rpy`

  This is used to pan over a child displayable relative to
the containing area. It works by interpolating the placement of the
the child, over time.

@param startpos: The initial coordinates of the child
relative to the containing area.

@param endpos: The coordinates of the child at the end of the
move.

@param time: The time it takes to move from startpos to endpos.

@param child: The child displayable.

@param repeat: True if we should repeat this forever.

@param bounce: True if we should bounce from the start to the end
to the start.

@param anim_timebase: True if we use the animation timebase, False to use the
displayable timebase.

@param time_warp: If not None, this is a function that takes a
fraction of the period (between 0.0 and 1.0), and returns a
new fraction of the period. Use this to warp time, applying
acceleration and deceleration to motions.

This can be used as a transition. See Motion for details.

#### MoveFactory
File: `game/ramen/200-etc.rpy`

#### MoveIn
File: `game/ramen/200-etc.rpy`

#### MoveOut
File: `game/ramen/200-etc.rpy`

#### MoveTransition
File: `game/ramen/200-etc.rpy`

  :doc: transition function
:args: (delay, enter=None, leave=None, old=False, layers=['master'], time_warp=None, enter_time_warp=None, leave_time_warp=None)
:name: MoveTransition

Returns a transition that interpolates the position of images (with the
same tag) in the old and new scenes.

`delay`
    The time it takes for the interpolation to finish.

`enter`
    If not None, images entering the scene will also be moved. The value
    of `enter` should be a transform that is applied to the image to
    get its starting position.

`leave`
    If not None, images leaving the scene will also be move. The value
    of `leave` should be a transform that is applied to the image to
    get its ending position.

`old`
    If true, the old image will be used in preference to the new one.

`layers`
    A list of layers that moves are applied to.

`time_warp`
    A time warp function that's applied to the interpolation. This
    takes a number between 0.0 and 1.0, and should return a number in
    the same range.

`enter_time_warp`
    A time warp function that's applied to images entering the scene.

`leave_time_warp`
    A time warp function that's applied to images leaving the scene.

#### Movie
File: `game/ramen/200-etc.rpy`

  :doc: movie

This is a displayable that shows the current movie.

`fps`
    The framerate that the movie should be shown at. (This is currently
    ignored, but the parameter is kept for backwards compatibility.
    The framerate is auto-detected.)

`size`
    This should be specified as either a tuple giving the width and
    height of the movie, or None to automatically adjust to the size
    of the playing movie. (If None, the displayable will be (0, 0)
    when the movie is not playing.)

`channel`
    The audio channel associated with this movie. When a movie file
    is played on that channel, it will be displayed in this Movie
    displayable. If this is not given, and the `play` is provided,
    a channel name is automatically selected.

`play`
    If given, this should be the path to a movie file. The movie
    file will be automatically played on `channel` when the Movie is
    shown, and automatically stopped when the movie is hidden.

`side_mask`
    If true, this tells Ren'Py to use the side-by-side mask mode for
    the Movie. In this case, the movie is divided in half. The left
    half is used for color information, while the right half is used
    for alpha information. The width of the displayable is half the
    width of the movie file.

    Where possible, `side_mask` should be used over `mask` as it has
    no chance of frames going out of sync.

`mask`
    If given, this should be the path to a movie file that is used as
    the alpha channel of this displayable. The movie file will be
    automatically played on `movie_channel` when the Movie is shown,
    and automatically stopped when the movie is hidden.

`mask_channel`
    The channel the alpha mask video is played on. If not given,
    defaults to `channel`\ _mask. (For example, if `channel` is "sprite",
    `mask_channel` defaults to "sprite_mask".)

`start_image`
    An image that is displayed when playback has started, but the
    first frame has not yet been decoded.

`image`
    An image that is displayed when `play` has been given, but the
    file it refers to does not exist. (For example, this can be used
    to create a slimmed-down mobile version that does not use movie
    sprites.) Users can also choose to fall back to this image as a
    preference if video is too taxing for their system. The image will
    also be used if the video plays, and then the movie ends.

``play_callback``
    If not None, a function that's used to start the movies playing.
    (This may do things like queue a transition between sprites, if
    desired.) It's called with the following arguments:

    `old`
        The old Movie object, or None if the movie is not playing.
    `new`
        The new Movie object.

    A movie object has the `play` parameter available as ``_play``,
    while the ``channel``, ``loop``, ``mask``, and ``mask_channel`` fields
    correspond to the given parameters.

    Generally, this will want to use :func:`renpy.music.play` to start
    the movie playing on the given channel, with synchro_start=True.
    A minimal implementation is::

        def play_callback(old, new):

            renpy.music.play(new._play, channel=new.channel, loop=new.loop, synchro_start=True)

            if new.mask:
                renpy.music.play(new.mask, channel=new.mask_channel, loop=new.loop, synchro_start=True)

    `loop`
        If False, the movie will not loop. If `image` is defined, the image
        will be displayed when the movie ends. Otherwise, the movie will
        become transparent.


This displayable will be transparent when the movie is not playing.

#### atm_drawn
File: `game/asset/atm/atm-def.rpy`

#### audio
File: `game/asset/atm/atm-def.rpy`

#### blinds
File: `game/asset/atm/atm-def.rpy`

  :doc: transition function
:args: (image, time, ramplen=8, reverse=False, alpha=True, time_warp=None)
:name: ImageDissolve

Returns a transition that dissolves the old scene into the new scene, using
an image to control the dissolve process. This means that white pixels will
dissolve in first, and black pixels will dissolve in last.

`image`
    A control image to use. This must be either an image file or
    image manipulator. The control image should be the size of
    the scenes being dissolved.

`time`
    The time the dissolve will take.

`ramplen`
    The length of the ramp to use. This must be an integer power
    of 2. When this is the default value of 8, when a white pixel
    is fully dissolved, a pixel 8 shades of gray darker will have
    completed one step of dissolving in.

`reverse`
    If True, black pixels will dissolve in before white pixels.

`alpha`
    Ignored.

`time_warp`
    A function that adjusts the timeline. If not None, this should be a
    function that takes a fractional time between 0.0 and 1.0, and returns
    a number in the same range.

::

    define circirisout = ImageDissolve("circiris.png", 1.0)
    define circirisin = ImageDissolve("circiris.png", 1.0, reverse=True)
    define circiristbigramp = ImageDissolve("circiris.png", 1.0, ramplen=256)

#### build
File: `game/asset/atm/atm-def.rpy`

#### c78_cardpath
File: `game/asset/atm/atm-def.rpy`

  unicode(object='') -> unicode object
unicode(string[, encoding[, errors]]) -> unicode object

Create a new Unicode object from the given encoded string.
encoding defaults to the current default string encoding.
errors can be 'strict', 'replace' or 'ignore' and defaults to 'strict'.

#### c78_dealer
File: `game/asset/atm/atm-def.rpy`

  Create a npc object. NPC, Non Player Character. a character of your renpy's visual novel.

## How to Create a NPC

### Namespace

``` bash
. mia.rpy
+ -- /sprite/
     +-- s0.png
     +-- s1.png
     +-- s2.png
     +-- s3.png
     +-- s4.png
+-- /pose/
     +-- smile.jpg
     +-- sad.jpg
     +-- bored.jpg
+-- audio/
+-- video/
+-- expression/
```

### python code

``` python
mia = npc('mia',name='Mia',lastname='Oranama')
mia.spriteanim('dance',('s0','s1','s3','s4','s3'),(0.25,1,1,1,1))
mia.set_phonenum()
mia.gain('love',10)
```

### renpy

``` python
show mia smile
mia 'Shall we dance?'
show mia dance
```

#### c78_dealer_name
File: `game/asset/atm/atm-def.rpy`

  unicode(object='') -> unicode object
unicode(string[, encoding[, errors]]) -> unicode object

Create a new Unicode object from the given encoded string.
encoding defaults to the current default string encoding.
errors can be 'strict', 'replace' or 'ignore' and defaults to 'strict'.

#### center
File: `game/asset/atm/atm-def.rpy`

#### centered
File: `game/asset/atm/atm-def.rpy`

  The character object contains information about a character. When
passed as the first argument to a say statement, it can control
the name that is displayed to the user, and the style of the label
showing the name, the text of the dialogue, and the window
containing both the label and the dialogue.

#### cfl
File: `game/asset/atm/atm-def.rpy`

#### character
File: `game/asset/atm/atm-def.rpy`

#### coba
File: `game/ramen/010-deprecaed.rpy`

#### color
File: `game/ramen/010-deprecaed.rpy`

  :doc: color class
:args: (color=None, hls=None, hsv=None, rgb=None, alpha=1.0)
:name: Color

The Color class is used to represent and manipulate colors and convert
between various color spaces. It also represents opacity in the form
of an alpha.

When creating a Color, at one of the `color`, `hls`, `hsv`, or `rgb`
arguments should be supplied. (If all are None, None is returned.)

`color`
    The color, in one of the standard formats Ren'Py understands. These
    are:

    * A Color object.
    * An (r, g, b) or (r, g, b, a) tuple, in which all the numbers are
      between 0 and 255.
    * A string giving a hexadecimal color, in the form "#rgb", "#rgba",
      "#rrggbb", or "#rrggbbaa".

`hls`
    A color in the hue-lightness-saturation color space. This should
    be supplied a three-component tuple, where each component is between
    0.0 and 1.0.

`hsv`
    A color in the hue-saturation-value color space. This should
    be supplied a three-component tuple, where each component is between
    0.0 and 1.0.

`rgb`
    A color in the red-green-blue color space. This should
    be supplied a three-component tuple, where each component is between
    0.0 and 1.0.

If the supplied color does not contain an alpha value, `alpha` is used.
`alpha` must be between 0.0 and 1.0.

Color objects can be used as 4-component tuples, where the components
are (red, green, blue, and alpha). When used as a tuple, the value
of each component is between 0 and 255.

Color objects support the +, -, and * operators, representing
component-wise addition, subtraction, and multiplication. Some uses
of these operators can cause the creation of colors with components
that are not in the supported range. Such colors should not be passed
to other parts of Ren'Py. (The normalize method can be called to return
a new color with the components limited to the proper range.)

A Color object has the following properties:

.. attribute:: hls

    Returns the color as a tuple of three floating point numbers giving
    hue, lightness, and saturation. Each component ranges between 0.0 and 1.0.

.. attribute:: hsv

    Returns the color as a tuple of three floating point numbers giving
    hue, saturation, and value. Each component ranges between 0.0 and 1.0.

.. attribute:: rgb

    Returns the color as a tuple of three floating point numbers giving
    the red, green, and blue components. Each component ranges between 0.0
    and 1.0.

.. attribute:: alpha

    Returns the alpha (opacity) of this Color as a number between 0.0 and
    1.0, where 0.0 is transparent and 1.0 is opaque.

.. attribute:: hexcode

    Returns a string containing a hex color code of the form #rrggbbaa
    or #rrggbb.

Color objects have the following methods. Since Colors are immutable,
these methods always return a new Color object.

#### config
File: `game/ramen/010-deprecaed.rpy`

#### container
File: `game/ramen/010-deprecaed.rpy`

#### copy
File: `game/ramen/010-deprecaed.rpy`

  Generic (shallow and deep) copying operations.

Interface summary:

        import copy

        x = copy.copy(y)        # make a shallow copy of y
        x = copy.deepcopy(y)    # make a deep copy of y

For module specific errors, copy.Error is raised.

The difference between shallow and deep copying is only relevant for
compound objects (objects that contain other objects, like lists or
class instances).

- A shallow copy constructs a new compound object and then (to the
  extent possible) inserts *the same objects* into it that the
  original contains.

- A deep copy constructs a new compound object and then, recursively,
  inserts *copies* into it of the objects found in the original.

Two problems often exist with deep copy operations that don't exist
with shallow copy operations:

 a) recursive objects (compound objects that, directly or indirectly,
    contain a reference to themselves) may cause a recursive loop

 b) because deep copy copies *everything* it may copy too much, e.g.
    administrative data structures that should be shared even between
    copies

Python's deep copy operation avoids these problems by:

 a) keeping a table of objects already copied during the current
    copying pass

 b) letting user-defined classes override the copying operation or the
    set of components copied

This version does not copy types like module, class, function, method,
nor stack trace, stack frame, nor file, socket, window, nor array, nor
any similar types.

Classes can use the same interfaces to control copying that they use
to control pickling: they can define methods called __getinitargs__(),
__getstate__() and __setstate__().  See the documentation for module
"pickle" for information on these methods.

#### cpuzzle_path
File: `game/ramen/010-deprecaed.rpy`

  str(object='') -> string

Return a nice string representation of the object.
If the argument is a string, the return value is the same object.

#### cpuzzle_vars
File: `game/asset/rowpuzzle/rowpuzzle-def.rpy`

#### datetime
File: `game/asset/rowpuzzle/rowpuzzle-def.rpy`

  Fast implementation of the datetime type.

#### default
File: `game/asset/rowpuzzle/rowpuzzle-def.rpy`

#### default_transition
File: `game/asset/rowpuzzle/rowpuzzle-def.rpy`

#### define
File: `game/asset/rowpuzzle/rowpuzzle-def.rpy`

#### delayed_blink
File: `game/asset/rowpuzzle/rowpuzzle-def.rpy`

#### demo
File: `game/asset/rowpuzzle/rowpuzzle-def.rpy`

  **From wikipedia:** Scenery is that which is used as a setting for a theatrical production. Scenery may be just about anything, from a single chair to an elaborately re-created street, no matter how large or how small, whether the item was custom-made or is the genuine item, appropriated for theatrical use.

See: [[scene example|game-scene]]

#### dict
File: `game/asset/rowpuzzle/rowpuzzle-def.rpy`

#### director
File: `game/asset/rowpuzzle/rowpuzzle-def.rpy`

#### dissolve
File: `game/asset/rowpuzzle/rowpuzzle-def.rpy`

  :doc: transition function
:args: (time, alpha=False, time_warp=None)
:name: Dissolve

Returns a transition that dissolves from the old scene to the new scene.

`time`
    The time the dissolve will take.

`alpha`
    Ignored.

`time_warp`
    A function that adjusts the timeline. If not None, this should be a
    function that takes a fractional time between 0.0 and 1.0, and returns
    a number in the same range.

#### e
File: `game/asset/rowpuzzle/rowpuzzle-def.rpy`

  unicode(object='') -> unicode object
unicode(string[, encoding[, errors]]) -> unicode object

Create a new Unicode object from the given encoded string.
encoding defaults to the current default string encoding.
errors can be 'strict', 'replace' or 'ignore' and defaults to 'strict'.

#### ease
File: `game/asset/rowpuzzle/rowpuzzle-def.rpy`

  :doc: transition function
:args: (delay, enter=None, leave=None, old=False, layers=['master'], time_warp=None, enter_time_warp=None, leave_time_warp=None)
:name: MoveTransition

Returns a transition that interpolates the position of images (with the
same tag) in the old and new scenes.

`delay`
    The time it takes for the interpolation to finish.

`enter`
    If not None, images entering the scene will also be moved. The value
    of `enter` should be a transform that is applied to the image to
    get its starting position.

`leave`
    If not None, images leaving the scene will also be move. The value
    of `leave` should be a transform that is applied to the image to
    get its ending position.

`old`
    If true, the old image will be used in preference to the new one.

`layers`
    A list of layers that moves are applied to.

`time_warp`
    A time warp function that's applied to the interpolation. This
    takes a number between 0.0 and 1.0, and should return a number in
    the same range.

`enter_time_warp`
    A time warp function that's applied to images entering the scene.

`leave_time_warp`
    A time warp function that's applied to images leaving the scene.

#### easeinbottom
File: `game/asset/rowpuzzle/rowpuzzle-def.rpy`

  :doc: transition function
:args: (delay, enter=None, leave=None, old=False, layers=['master'], time_warp=None, enter_time_warp=None, leave_time_warp=None)
:name: MoveTransition

Returns a transition that interpolates the position of images (with the
same tag) in the old and new scenes.

`delay`
    The time it takes for the interpolation to finish.

`enter`
    If not None, images entering the scene will also be moved. The value
    of `enter` should be a transform that is applied to the image to
    get its starting position.

`leave`
    If not None, images leaving the scene will also be move. The value
    of `leave` should be a transform that is applied to the image to
    get its ending position.

`old`
    If true, the old image will be used in preference to the new one.

`layers`
    A list of layers that moves are applied to.

`time_warp`
    A time warp function that's applied to the interpolation. This
    takes a number between 0.0 and 1.0, and should return a number in
    the same range.

`enter_time_warp`
    A time warp function that's applied to images entering the scene.

`leave_time_warp`
    A time warp function that's applied to images leaving the scene.

#### easeinleft
File: `game/asset/rowpuzzle/rowpuzzle-def.rpy`

  :doc: transition function
:args: (delay, enter=None, leave=None, old=False, layers=['master'], time_warp=None, enter_time_warp=None, leave_time_warp=None)
:name: MoveTransition

Returns a transition that interpolates the position of images (with the
same tag) in the old and new scenes.

`delay`
    The time it takes for the interpolation to finish.

`enter`
    If not None, images entering the scene will also be moved. The value
    of `enter` should be a transform that is applied to the image to
    get its starting position.

`leave`
    If not None, images leaving the scene will also be move. The value
    of `leave` should be a transform that is applied to the image to
    get its ending position.

`old`
    If true, the old image will be used in preference to the new one.

`layers`
    A list of layers that moves are applied to.

`time_warp`
    A time warp function that's applied to the interpolation. This
    takes a number between 0.0 and 1.0, and should return a number in
    the same range.

`enter_time_warp`
    A time warp function that's applied to images entering the scene.

`leave_time_warp`
    A time warp function that's applied to images leaving the scene.

#### easeinright
File: `game/asset/rowpuzzle/rowpuzzle-def.rpy`

  :doc: transition function
:args: (delay, enter=None, leave=None, old=False, layers=['master'], time_warp=None, enter_time_warp=None, leave_time_warp=None)
:name: MoveTransition

Returns a transition that interpolates the position of images (with the
same tag) in the old and new scenes.

`delay`
    The time it takes for the interpolation to finish.

`enter`
    If not None, images entering the scene will also be moved. The value
    of `enter` should be a transform that is applied to the image to
    get its starting position.

`leave`
    If not None, images leaving the scene will also be move. The value
    of `leave` should be a transform that is applied to the image to
    get its ending position.

`old`
    If true, the old image will be used in preference to the new one.

`layers`
    A list of layers that moves are applied to.

`time_warp`
    A time warp function that's applied to the interpolation. This
    takes a number between 0.0 and 1.0, and should return a number in
    the same range.

`enter_time_warp`
    A time warp function that's applied to images entering the scene.

`leave_time_warp`
    A time warp function that's applied to images leaving the scene.

#### easeintop
File: `game/asset/rowpuzzle/rowpuzzle-def.rpy`

  :doc: transition function
:args: (delay, enter=None, leave=None, old=False, layers=['master'], time_warp=None, enter_time_warp=None, leave_time_warp=None)
:name: MoveTransition

Returns a transition that interpolates the position of images (with the
same tag) in the old and new scenes.

`delay`
    The time it takes for the interpolation to finish.

`enter`
    If not None, images entering the scene will also be moved. The value
    of `enter` should be a transform that is applied to the image to
    get its starting position.

`leave`
    If not None, images leaving the scene will also be move. The value
    of `leave` should be a transform that is applied to the image to
    get its ending position.

`old`
    If true, the old image will be used in preference to the new one.

`layers`
    A list of layers that moves are applied to.

`time_warp`
    A time warp function that's applied to the interpolation. This
    takes a number between 0.0 and 1.0, and should return a number in
    the same range.

`enter_time_warp`
    A time warp function that's applied to images entering the scene.

`leave_time_warp`
    A time warp function that's applied to images leaving the scene.

#### easeoutbottom
File: `game/asset/rowpuzzle/rowpuzzle-def.rpy`

  :doc: transition function
:args: (delay, enter=None, leave=None, old=False, layers=['master'], time_warp=None, enter_time_warp=None, leave_time_warp=None)
:name: MoveTransition

Returns a transition that interpolates the position of images (with the
same tag) in the old and new scenes.

`delay`
    The time it takes for the interpolation to finish.

`enter`
    If not None, images entering the scene will also be moved. The value
    of `enter` should be a transform that is applied to the image to
    get its starting position.

`leave`
    If not None, images leaving the scene will also be move. The value
    of `leave` should be a transform that is applied to the image to
    get its ending position.

`old`
    If true, the old image will be used in preference to the new one.

`layers`
    A list of layers that moves are applied to.

`time_warp`
    A time warp function that's applied to the interpolation. This
    takes a number between 0.0 and 1.0, and should return a number in
    the same range.

`enter_time_warp`
    A time warp function that's applied to images entering the scene.

`leave_time_warp`
    A time warp function that's applied to images leaving the scene.

#### easeoutleft
File: `game/asset/rowpuzzle/rowpuzzle-def.rpy`

  :doc: transition function
:args: (delay, enter=None, leave=None, old=False, layers=['master'], time_warp=None, enter_time_warp=None, leave_time_warp=None)
:name: MoveTransition

Returns a transition that interpolates the position of images (with the
same tag) in the old and new scenes.

`delay`
    The time it takes for the interpolation to finish.

`enter`
    If not None, images entering the scene will also be moved. The value
    of `enter` should be a transform that is applied to the image to
    get its starting position.

`leave`
    If not None, images leaving the scene will also be move. The value
    of `leave` should be a transform that is applied to the image to
    get its ending position.

`old`
    If true, the old image will be used in preference to the new one.

`layers`
    A list of layers that moves are applied to.

`time_warp`
    A time warp function that's applied to the interpolation. This
    takes a number between 0.0 and 1.0, and should return a number in
    the same range.

`enter_time_warp`
    A time warp function that's applied to images entering the scene.

`leave_time_warp`
    A time warp function that's applied to images leaving the scene.

#### easeoutright
File: `game/asset/rowpuzzle/rowpuzzle-def.rpy`

  :doc: transition function
:args: (delay, enter=None, leave=None, old=False, layers=['master'], time_warp=None, enter_time_warp=None, leave_time_warp=None)
:name: MoveTransition

Returns a transition that interpolates the position of images (with the
same tag) in the old and new scenes.

`delay`
    The time it takes for the interpolation to finish.

`enter`
    If not None, images entering the scene will also be moved. The value
    of `enter` should be a transform that is applied to the image to
    get its starting position.

`leave`
    If not None, images leaving the scene will also be move. The value
    of `leave` should be a transform that is applied to the image to
    get its ending position.

`old`
    If true, the old image will be used in preference to the new one.

`layers`
    A list of layers that moves are applied to.

`time_warp`
    A time warp function that's applied to the interpolation. This
    takes a number between 0.0 and 1.0, and should return a number in
    the same range.

`enter_time_warp`
    A time warp function that's applied to images entering the scene.

`leave_time_warp`
    A time warp function that's applied to images leaving the scene.

#### easeouttop
File: `game/asset/rowpuzzle/rowpuzzle-def.rpy`

  :doc: transition function
:args: (delay, enter=None, leave=None, old=False, layers=['master'], time_warp=None, enter_time_warp=None, leave_time_warp=None)
:name: MoveTransition

Returns a transition that interpolates the position of images (with the
same tag) in the old and new scenes.

`delay`
    The time it takes for the interpolation to finish.

`enter`
    If not None, images entering the scene will also be moved. The value
    of `enter` should be a transform that is applied to the image to
    get its starting position.

`leave`
    If not None, images leaving the scene will also be move. The value
    of `leave` should be a transform that is applied to the image to
    get its ending position.

`old`
    If true, the old image will be used in preference to the new one.

`layers`
    A list of layers that moves are applied to.

`time_warp`
    A time warp function that's applied to the interpolation. This
    takes a number between 0.0 and 1.0, and should return a number in
    the same range.

`enter_time_warp`
    A time warp function that's applied to images entering the scene.

`leave_time_warp`
    A time warp function that's applied to images leaving the scene.

#### ico
File: `game/theme/fonts/icon/icoram.rpy`

  Translate Ramen Ico Webfont, see demo.html in the 'fonts/icon' for the list

#### icon
File: `game/theme/fonts/icon/icoram.rpy`

#### im
File: `game/theme/fonts/icon/icoram.rpy`

#### inventory
File: `game/theme/fonts/icon/icoram.rpy`

#### irisin
File: `game/theme/fonts/icon/icoram.rpy`

  :doc: transition function
:args: (time, mode="slideright", startcrop=(0.0, 0.0, 0.0, 1.0), startpos=(0.0, 0.0), endcrop=(0.0, 0.0, 1.0, 1.0), endpos=(0.0, 0.0), topnew=True)
:name: CropMove

Returns a transition that works by cropping a scene and positioning it on the
screen. This can be used to implement a variety of effects, all of which
involve changing rectangular slices of scenes.

`time`
    The time the transition takes.

`mode`
    The name of the mode of the transition. There are three groups
    of modes: wipes, slides, and other. This can also be "custom",
    to allow a custom mode to be defined.

    In a wipe, the image stays fixed, and more of it is revealed as
    the transition progresses. For example, in "wiperight", a wipe from left to right, first the left edge of the image is
    revealed at the left edge of the screen, then the center of the image,
    and finally the right side of the image at the right of the screen.
    Other supported wipes are "wipeleft", "wipedown", and "wipeup".

    In a slide, the image moves. So in a "slideright", the right edge of the
    image starts at the left edge of the screen, and moves to the right
    as the transition progresses. Other slides are "slideleft", "slidedown",
    and "slideup".

    There are also slideaways, in which the old image moves on top of
    the new image. Slideaways include "slideawayright", "slideawayleft",
    "slideawayup", and "slideawaydown".

    We also support a rectangular iris in with "irisin" and a
    rectangular iris out with "irisout".

The following parameters are only respected if the mode is "custom". Positions
are relative to the size of the screen, while the crops are relative to the
size of the image. So a crop of (0.25, 0.0, 0.5, 1.0) takes the middle
half of an image.

`startcrop`
    The starting rectangle that is cropped out of the
    top image. A 4-element tuple containing x, y, width, and height.

`startpos`
    The starting place that the top image is drawn
    to the screen at, a 2-element tuple containing x and y.

`endcrop`
    The ending rectangle that is cropped out of the
    top image. A 4-element tuple containing x, y, width, and height.

`endpos`
    The ending place that the top image is drawn
    to the screen at, a 2-element tuple containing x and y.

`topnew`
    If true, the scene that is cropped and moved (and is on top of
    the other scene) is the new scene. If false, it is the old scene.

::

    define wiperight = CropMove(1.0, "wiperight")
    define wipeleft = CropMove(1.0, "wipeleft")
    define wipeup = CropMove(1.0, "wipeup")
    define wipedown = CropMove(1.0, "wipedown")

    define slideright = CropMove(1.0, "slideright")
    define slideleft = CropMove(1.0, "slideleft")
    define slideup = CropMove(1.0, "slideup")
    define slidedown = CropMove(1.0, "slidedown")

    define slideawayright = CropMove(1.0, "slideawayright")
    define slideawayleft = CropMove(1.0, "slideawayleft")
    define slideawayup = CropMove(1.0, "slideawayup")
    define slideawaydown = CropMove(1.0, "slideawaydown")

    define irisout = CropMove(1.0, "irisout")
    define irisin = CropMove(1.0, "irisin")

#### irisout
File: `game/theme/fonts/icon/icoram.rpy`

  :doc: transition function
:args: (time, mode="slideright", startcrop=(0.0, 0.0, 0.0, 1.0), startpos=(0.0, 0.0), endcrop=(0.0, 0.0, 1.0, 1.0), endpos=(0.0, 0.0), topnew=True)
:name: CropMove

Returns a transition that works by cropping a scene and positioning it on the
screen. This can be used to implement a variety of effects, all of which
involve changing rectangular slices of scenes.

`time`
    The time the transition takes.

`mode`
    The name of the mode of the transition. There are three groups
    of modes: wipes, slides, and other. This can also be "custom",
    to allow a custom mode to be defined.

    In a wipe, the image stays fixed, and more of it is revealed as
    the transition progresses. For example, in "wiperight", a wipe from left to right, first the left edge of the image is
    revealed at the left edge of the screen, then the center of the image,
    and finally the right side of the image at the right of the screen.
    Other supported wipes are "wipeleft", "wipedown", and "wipeup".

    In a slide, the image moves. So in a "slideright", the right edge of the
    image starts at the left edge of the screen, and moves to the right
    as the transition progresses. Other slides are "slideleft", "slidedown",
    and "slideup".

    There are also slideaways, in which the old image moves on top of
    the new image. Slideaways include "slideawayright", "slideawayleft",
    "slideawayup", and "slideawaydown".

    We also support a rectangular iris in with "irisin" and a
    rectangular iris out with "irisout".

The following parameters are only respected if the mode is "custom". Positions
are relative to the size of the screen, while the crops are relative to the
size of the image. So a crop of (0.25, 0.0, 0.5, 1.0) takes the middle
half of an image.

`startcrop`
    The starting rectangle that is cropped out of the
    top image. A 4-element tuple containing x, y, width, and height.

`startpos`
    The starting place that the top image is drawn
    to the screen at, a 2-element tuple containing x and y.

`endcrop`
    The ending rectangle that is cropped out of the
    top image. A 4-element tuple containing x, y, width, and height.

`endpos`
    The ending place that the top image is drawn
    to the screen at, a 2-element tuple containing x and y.

`topnew`
    If true, the scene that is cropped and moved (and is on top of
    the other scene) is the new scene. If false, it is the old scene.

::

    define wiperight = CropMove(1.0, "wiperight")
    define wipeleft = CropMove(1.0, "wipeleft")
    define wipeup = CropMove(1.0, "wipeup")
    define wipedown = CropMove(1.0, "wipedown")

    define slideright = CropMove(1.0, "slideright")
    define slideleft = CropMove(1.0, "slideleft")
    define slideup = CropMove(1.0, "slideup")
    define slidedown = CropMove(1.0, "slidedown")

    define slideawayright = CropMove(1.0, "slideawayright")
    define slideawayleft = CropMove(1.0, "slideawayleft")
    define slideawayup = CropMove(1.0, "slideawayup")
    define slideawaydown = CropMove(1.0, "slideawaydown")

    define irisout = CropMove(1.0, "irisout")
    define irisin = CropMove(1.0, "irisin")

#### item
File: `game/theme/fonts/icon/icoram.rpy`

#### item_view
File: `game/ramen/010-deprecaed.rpy`

#### json
File: `game/ramen/010-deprecaed.rpy`

  JSON (JavaScript Object Notation) <http://json.org> is a subset of
JavaScript syntax (ECMA-262 3rd edition) used as a lightweight data
interchange format.

:mod:`json` exposes an API familiar to users of the standard library
:mod:`marshal` and :mod:`pickle` modules. It is the externally maintained
version of the :mod:`json` library contained in Python 2.6, but maintains
compatibility with Python 2.4 and Python 2.5 and (currently) has
significant performance advantages, even without using the optional C
extension for speedups.

Encoding basic Python object hierarchies::

    >>> import json
    >>> json.dumps(['foo', {'bar': ('baz', None, 1.0, 2)}])
    '["foo", {"bar": ["baz", null, 1.0, 2]}]'
    >>> print json.dumps("\"foo\bar")
    "\"foo\bar"
    >>> print json.dumps(u'\u1234')
    "\u1234"
    >>> print json.dumps('\\')
    "\\"
    >>> print json.dumps({"c": 0, "b": 0, "a": 0}, sort_keys=True)
    {"a": 0, "b": 0, "c": 0}
    >>> from StringIO import StringIO
    >>> io = StringIO()
    >>> json.dump(['streaming API'], io)
    >>> io.getvalue()
    '["streaming API"]'

Compact encoding::

    >>> import json
    >>> json.dumps([1,2,3,{'4': 5, '6': 7}], sort_keys=True, separators=(',',':'))
    '[1,2,3,{"4":5,"6":7}]'

Pretty printing::

    >>> import json
    >>> print json.dumps({'4': 5, '6': 7}, sort_keys=True,
    ...                  indent=4, separators=(',', ': '))
    {
        "4": 5,
        "6": 7
    }

Decoding JSON::

    >>> import json
    >>> obj = [u'foo', {u'bar': [u'baz', None, 1.0, 2]}]
    >>> json.loads('["foo", {"bar":["baz", null, 1.0, 2]}]') == obj
    True
    >>> json.loads('"\\"foo\\bar"') == u'"foo\x08ar'
    True
    >>> from StringIO import StringIO
    >>> io = StringIO('["streaming API"]')
    >>> json.load(io)[0] == 'streaming API'
    True

Specializing JSON object decoding::

    >>> import json
    >>> def as_complex(dct):
    ...     if '__complex__' in dct:
    ...         return complex(dct['real'], dct['imag'])
    ...     return dct
    ...
    >>> json.loads('{"__complex__": true, "real": 1, "imag": 2}',
    ...     object_hook=as_complex)
    (1+2j)
    >>> from decimal import Decimal
    >>> json.loads('1.1', parse_float=Decimal) == Decimal('1.1')
    True

Specializing JSON object encoding::

    >>> import json
    >>> def encode_complex(obj):
    ...     if isinstance(obj, complex):
    ...         return [obj.real, obj.imag]
    ...     raise TypeError(repr(o) + " is not JSON serializable")
    ...
    >>> json.dumps(2 + 1j, default=encode_complex)
    '[2.0, 1.0]'
    >>> json.JSONEncoder(default=encode_complex).encode(2 + 1j)
    '[2.0, 1.0]'
    >>> ''.join(json.JSONEncoder(default=encode_complex).iterencode(2 + 1j))
    '[2.0, 1.0]'

Using json.tool from the shell to validate and pretty-print::

    $ echo '{"json":"obj"}' | python -m json.tool
    {
        "json": "obj"
    }
    $ echo '{ 1.2:3.4}' | python -m json.tool
    Expecting property name enclosed in double quotes: line 1 column 3 (char 2)

#### last_label
File: `game/ramen/010-deprecaed.rpy`

  unicode(object='') -> unicode object
unicode(string[, encoding[, errors]]) -> unicode object

Create a new Unicode object from the given encoded string.
encoding defaults to the current default string encoding.
errors can be 'strict', 'replace' or 'ignore' and defaults to 'strict'.

#### layeredimage
File: `game/ramen/010-deprecaed.rpy`

#### layout
File: `game/ramen/010-deprecaed.rpy`

#### left
File: `game/ramen/010-deprecaed.rpy`

#### library
File: `game/ramen/010-deprecaed.rpy`

#### list
File: `game/ramen/010-deprecaed.rpy`

#### main_menu
File: `game/ramen/010-deprecaed.rpy`

  bool(x) -> bool

Returns True when the argument x is true, False otherwise.
The builtins True and False are the only two instances of the class bool.
The class bool is a subclass of the class int, and cannot be subclassed.

#### map_goto
File: `game/asset/map/map-def.rpy`

#### map_item
File: `game/asset/map/map-def.rpy`

  Put map_item into map.

``` python

init -2 python:
    map_item(world_map,'home',
        title = 'Home',
        ico = 'home',
        x = 210,
        y = 252,
        goto='plex_side'
    )

label start:
    show screen map_screen(obj)

```

#### math
File: `game/asset/map/map-def.rpy`

  This module is always available.  It provides access to the
mathematical functions defined by the C standard.

#### mc
File: `game/asset/map/map-def.rpy`

  Create player object

Say, our character has cash 200, and musical ability:

``` python
    mc = player(
        score=0,
        level=0,
        cash=200,
        pref=0,
        bank=999
    )
    mc.ability = ['music']
```

#### mc__
File: `game/asset/map/map-def.rpy`

  Create a npc object. NPC, Non Player Character. a character of your renpy's visual novel.

## How to Create a NPC

### Namespace

``` bash
. mia.rpy
+ -- /sprite/
     +-- s0.png
     +-- s1.png
     +-- s2.png
     +-- s3.png
     +-- s4.png
+-- /pose/
     +-- smile.jpg
     +-- sad.jpg
     +-- bored.jpg
+-- audio/
+-- video/
+-- expression/
```

### python code

``` python
mia = npc('mia',name='Mia',lastname='Oranama')
mia.spriteanim('dance',('s0','s1','s3','s4','s3'),(0.25,1,1,1,1))
mia.set_phonenum()
mia.gain('love',10)
```

### renpy

``` python
show mia smile
mia 'Shall we dance?'
show mia dance
```

#### mc_name
File: `game/asset/map/map-def.rpy`

  unicode(object='') -> unicode object
unicode(string[, encoding[, errors]]) -> unicode object

Create a new Unicode object from the given encoded string.
encoding defaults to the current default string encoding.
errors can be 'strict', 'replace' or 'ignore' and defaults to 'strict'.

#### mc_side
File: `game/asset/map/map-def.rpy`

#### pc_activated
File: `game/asset/appcontainer/pc-def.rpy`

#### pc_comboclose
File: `game/asset/appcontainer/pc-def.rpy`

  Hide every pc screens ('pc_'), and clear its `rbc`.

#### persistent
File: `game/asset/appcontainer/pc-def.rpy`

#### phone_dialing
File: `game/asset/appcontainer/pc-def.rpy`

  The character object contains information about a character. When
passed as the first argument to a say statement, it can control
the name that is displayed to the user, and the style of the label
showing the name, the text of the dialogue, and the window
containing both the label and the dialogue.

#### phone_hangup
File: `game/asset/appcontainer/pc-def.rpy`

  The character object contains information about a character. When
passed as the first argument to a say statement, it can control
the name that is displayed to the user, and the style of the label
showing the name, the text of the dialogue, and the window
containing both the label and the dialogue.

#### phone_ringging
File: `game/asset/appcontainer/pc-def.rpy`

#### phone_speak
File: `game/asset/appcontainer/pc-def.rpy`

#### phone_status
File: `game/asset/appcontainer/pc-def.rpy`

  The character object contains information about a character. When
passed as the first argument to a say statement, it can control
the name that is displayed to the user, and the style of the label
showing the name, the text of the dialogue, and the window
containing both the label and the dialogue.

#### pixellate
File: `game/asset/appcontainer/pc-def.rpy`

  :doc: transition function
:args: (time, steps)
:name: Pixellate

Returns a transition that pixellates out the old screen, and then
pixellates in the new screen.

`time`
    The total time the transition will take, in seconds.

`steps`
    The number of steps that will occur, in each direction. Each step
    creates pixels about twice the size of those in the previous step,
    so a 5-step pixellation will create 32x32 pixels.

#### player
File: `game/asset/appcontainer/pc-def.rpy`

  Create player object

Say, our character has cash 200, and musical ability:

``` python
    mc = player(
        score=0,
        level=0,
        cash=200,
        pref=0,
        bank=999
    )
    mc.ability = ['music']
```

#### pocket
File: `game/asset/appcontainer/pc-def.rpy`

#### rai_dict_unpack
File: `game/asset/ramendev/asv-def.rpy`

#### rai_mval
File: `game/asset/ramendev/asv-def.rpy`

#### ram
File: `game/asset/ramendev/asv-def.rpy`

  Ramen Assets management, a simple plugins system for ramen renpy.
Beware as It's could be almost everything?

``` python

init -90 python:

    ram = ramen_assets('ram')

init -10 python:

    # provide information about cshooter

    ram.component(
        'cshooter',
        title = "Click Shooter - Minigame",
        version = "1.0",
    )

    # create cshooter-minigame.rpa for distributions

    build.archive("cshooter-minigame", "all")
    build.classify('game/'+ramu.fn_getdir()+'/**', 'cshooter-minigame')

```

#### ramen_ambient
File: `game/asset/ambient/ambient-def.rpy`

  It's a shortcut to
``` python
$ renpy.show_screen('ramen_ambient',what=what)
```

#### ramen_assets
File: `game/asset/ambient/ambient-def.rpy`

  Ramen Assets management, a simple plugins system for ramen renpy.
Beware as It's could be almost everything?

``` python

init -90 python:

    ram = ramen_assets('ram')

init -10 python:

    # provide information about cshooter

    ram.component(
        'cshooter',
        title = "Click Shooter - Minigame",
        version = "1.0",
    )

    # create cshooter-minigame.rpa for distributions

    build.archive("cshooter-minigame", "all")
    build.classify('game/'+ramu.fn_getdir()+'/**', 'cshooter-minigame')

```

#### ramen_cot
File: `game/ramen/100-events.rpy`

  Cost of time. Make game harder using `rbc.tick`

#### Example:

``` python
    ramen_cot(2,hygiene=0.5,vital=0.25)
```

Every 2 hours, reduce `hygiene` and `vital` from `mc.stat`

#### ramen_dev
File: `game/asset/ramendev/asv-def.rpy`

#### ramen_documentation
File: `game/asset/ramendev/asv-def.rpy`

  Create a md documentations from __doc__. base on pydoc but customized for renpy/ramen 

#### ramen_episodes
File: `game/asset/ramendev/asv-def.rpy`

  Ramen Episodes Module - Function Set

#### ramen_event_isoccur
File: `game/ramen/100-events.rpy`

#### ramen_event_occuring
File: `game/ramen/100-events.rpy`

#### ramen_hud_toggle
File: `game/asset/hud/hud.rpy`

#### ramen_ingamenotify
File: `game/ramen/010-commons.rpy`

#### ramen_labelcallback
File: `game/ramen/100-events.rpy`

#### ramen_nosideimage
File: `game/ramen/100-define.rpy`

#### ramen_object
File: `game/ramen/100-define.rpy`

#### ramen_phone_cb_dialing
File: `game/asset/appcontainer/phone-def.rpy`

  Provide callback function for `phone_dialing`.

#### ramen_phone_cb_hangup
File: `game/asset/appcontainer/phone-def.rpy`

  Provide callback function for `phone_hangup`.

#### ramen_phone_dering
File: `game/asset/appcontainer/phone-def.rpy`

  Make phone ringging in stories. 

#### ramen_util
File: `game/asset/appcontainer/phone-def.rpy`

#### ramendev_gui_propCollect
File: `game/asset/ramendev/asv-def.rpy`

#### ramendoc
File: `game/asset/ramendev/asv-def.rpy`

  Create a md documentations from __doc__. base on pydoc but customized for renpy/ramen 

#### ramenepisode
File: `game/asset/ramendev/asv-def.rpy`

  Ramen Native Object. It's just like [[ramen_object]] but without functions. The reason why `rn_obj` was not a base class for `ramen_object`. It's because `ramen_object` was created first in this project; it's better late than sorry.

#### ramu
File: `game/asset/ramendev/asv-def.rpy`

#### random
File: `game/asset/ramendev/asv-def.rpy`

  Random variable generators.

    integers
    --------
           uniform within range

    sequences
    ---------
           pick random element
           pick random sample
           generate random permutation

    distributions on the real line:
    ------------------------------
           uniform
           triangular
           normal (Gaussian)
           lognormal
           negative exponential
           gamma
           beta
           pareto
           Weibull

    distributions on the circle (angles 0 to 2pi)
    ---------------------------------------------
           circular uniform
           von Mises

General notes on the underlying Mersenne Twister core generator:

* The period is 2**19937-1.
* It is one of the most extensively tested generators in existence.
* Without a direct way to compute N steps forward, the semantics of
  jumpahead(n) are weakened to simply jump to another distant state and rely
  on the large period to avoid overlapping sequences.
* The random() method is implemented in C, executes in a single Python step,
  and is, therefore, threadsafe.

#### smp_activated
File: `game/asset/appcontainer/phone-def.rpy`

#### smp_comboclose
File: `game/asset/appcontainer/phone-def.rpy`

  Hide every phone screens ('smp_'), and clear its `rbc`.

#### smp_pullup
File: `game/asset/appcontainer/phone-def.rpy`

#### start_guicollect
File: `game/asset/ramendev/asv-def.rpy`

#### stock
File: `game/asset/ramendev/asv-def.rpy`

#### store
File: `game/asset/ramendev/asv-def.rpy`

#### string
File: `game/asset/ramendev/asv-def.rpy`

  A collection of string operations (most are no longer used).

Warning: most of the code you see here isn't normally used nowadays.
Beginning with Python 1.6, many of these functions are implemented as
methods on the standard string object. They used to be implemented by
a built-in module called strop, but strop is now obsolete itself.

Public module variables:

whitespace -- a string containing all characters considered whitespace
lowercase -- a string containing all characters considered lowercase letters
uppercase -- a string containing all characters considered uppercase letters
letters -- a string containing all characters considered letters
digits -- a string containing all characters considered decimal digits
hexdigits -- a string containing all characters considered hexadecimal digits
octdigits -- a string containing all characters considered octal digits
punctuation -- a string containing all characters considered punctuation
printable -- a string containing all characters considered printable

#### style
File: `game/asset/ramendev/asv-def.rpy`

  The object exported as style in the store.

#### suppress_overlay
File: `game/asset/ramendev/asv-def.rpy`

  bool(x) -> bool

Returns True when the argument x is true, False otherwise.
The builtins True and False are the only two instances of the class bool.
The class bool is a subclass of the class int, and cannot be subclassed.

---

Generated by ramendoc()