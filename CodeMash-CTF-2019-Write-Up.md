## Challenge 1 - ASCII Art - Easy

### Description
<pre>I love ASCII art. What about you?

<code> ##99##  #109##  ##49### ####57#      ####  ####  #####  ####### ##   ##
#45  ## ###  97# ##  115 99#          ########## ### ### ###  ## ##   ##
105     45    ## 67   ## ###79##      ##  ##  ## ####### #####   #######
68      ##    69 ##   45 #97####      ##  ##  ## #######   ##### #######
###  49 110  ### ##  116 45#          ##  ##  ## ##   ## ##   ## ##   ##
 #72###  ##52##  #82#### ####68#      ##  ##  ## ##   ## ####### ##   ##
</code></pre>

### Hint
<pre>This one's easy, really. Look at the numbers, what could they represent?</pre>

Didn't need the hint for this one (or any of the easy ones but providing them for completeness). Looking at the text there are numbers embedded in the ASCII art spelling of CodeMash. Being a developer I could have just written a quick python script to parse out the numbers and convert them to ASCII but being lazy I just pasted it into https://www.branah.com/ascii-converter. The result:

<pre><code> ##c##  #m##  ##1### ####9#      ####  ####  #####  ####### ##   ##
#-  ## ###  a# ##  s c#          ########## ### ### ###  ## ##   ##
i     -    ## C   ## ###O##      ##  ##  ## ####### #####   #######
D      ##    E ##   - #a####      ##  ##  ## #######   ##### #######
###  1 n  ### ##  t -#          ##  ##  ## ##   ## ##   ## ##   ##
 #H###  ##4##  #R#### ####D#      ##  ##  ## ##   ## ####### ##   ##
</code></pre>
Picking out the characters give us the flag:

<pre>cm19-asci-CODE-a1nt-H4RD</pre>

## Challenge 2 - Busted File - Medium

### Description
<pre>Mommy told you not to store your important files on those old diskettes. Can you repair the file?</pre>

Attached file: https://github.com/Brandon-J-Campbell/ctf/blob/master/busted.zip

### Hint
<pre>Have you heard of magic numbers?</pre>

I obviously tried to just unzip this file initially.

<pre>> unzip busted.zip
Archive:  busted.zip
file #1:  bad zipfile offset (local header sig):  0
</pre>

So there's something wrong with this zip file. Opening it up in a hex editor reveals the first 4 bytes to be "DEADBEEF". Through a little online searching I find that they should be "504B0304" for a valid zip file. I unzipped the file now and it produces https://github.com/Brandon-J-Campbell/ctf/blob/master/image.jpg. Drop that into the hex editor and it reveals the flag:

<pre>cm19-disk-3tte-N0st-algy</pre>