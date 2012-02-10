# Vim Tips

  * [Vimdiff](http://dailyvim.tumblr.com/post/1115482104/vimdiff)

# NerdTree

  * Use the natural vim navigation keys `hjkl` to navigate the files.
  * Press `o` to open the file in a new buffer or open/close directory.
  * Press `t` to open the file in a new tab.
  * Press `i` to open the file in a new horizontal split.
  * Press `s` to open the file in a new vertical split.
  * Press `p` to go to parent directory.
  * Press `r` to refresh the current directory.

# RagTag

    CTRL+X /       Close the last open HTML tag
    CTRL+X SPACE   Create open/close HTML tags from the typed word
    CTRL+X CR      The same as CTRL+X SPACE but puts a newspace in between
    CTRL+X !       Insert HTML doctype
    CTRL+X @       Insert CSS stylesheet
    CTRL+X #       Insert meta content-type meta tag
    CTRL+X $       Load JavaScript document

For the following mappings, suppose that you have typed `foo`.

    Mapping        Result
    ---------      -----------
    CTRL+X =       foo<%= | %>
    CTRL+X +       <%= foo| %>
    CTRL+X -       foo<% | %>
    CTRL+X _       <% foo| %>
    CTRL+X '       foo<%# | %>
    CTRL+X "       <%# foo| %>

# surround

Adding surroundings:

    Text              Command      New Text
    ---------------   -------      -----------
    Hello w|orld!     ysiw)        Hello (world)!
    Hello w|orld!     csw)         Hello (world)!
    fo|o              ysiwt<html>  <html>foo</html>
    foo quu|x baz     yss"         "foo quux baz"
    foo quu|x baz     ySS"         "
                                   foo quux baz
                                   "

Changing surroundings:

    Text              Command    New Text
    ---------------   -------    -----------
    "Hello |world!"   cs"'       'Hello world!'
    "Hello |world!"   cs"<q>     <q>Hello world!</q>
    (123+4|56)/2      cs)]       [123+456]/2
    (123+4|56)/2      cs)[       [ 123+456 ]/2
    <div>foo|</div>   cst<p>     <p>foo</p>
    fo|o!             csw'       'foo'!
    fo|o!             csW'       'foo!'

Deleting surroundings:

    Text              Command    New Text
    ---------------   -------    -----------
    'Hello W|orld'    ds'        Hello World
    (12|3+4*56)/2     ds(        123+4*56/2
    <div>fo|o</div>   dst        foo

Note: `|` is the position of cursor in these examples.

# Vim mark quick reference
[http://www.linux.com/archive/feature/54159]

mx tells Vim to add a mark called x.

`x tells Vim to return to the line and column for mark x.

'x tells Vim to return to the beginning of the line where mark x is set.

`. moves the cursor to the line and column where the last edit was made.

'. moves the cursor to the line where the last edit was made.

'" moves the cursor to the last position of the cursor when you exited the previous session.

:marks shows all marks set.

:marks x shows the mark named x.

:jumps shows the jumplist.

Ctrl-o moves the cursor to the last jump.

Ctrl-i moves the cursor to the previous jump.

H moves the cursor to the top of the screen or viewport.

M moves the cursor to the middle of the screen or viewport.

L moves the cursor to the bottom of the screen or viewport.


# Jumping
    nG - jump to line n ("line 5, Go")
    C-o - jump backwards ("out")
    C-i - jump forwards ("in")
    L - jump to bottom of screen ("low")
    M - jump to middle of screen ("middle")
    H - jump to top of screen ("high")
    zt - put this line at the 't'op of the screen
    zb - put this line at the 'b'ottom of the screen
    zz - put this line at the middle of the screen

