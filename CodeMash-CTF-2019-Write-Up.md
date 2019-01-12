The CodeMash conference is held in January in tropical Sandusky, Ohio at the Kalahari Resort and Convention Center. It's geared toward developers but there has been a concerted effort the last few years to focus some on secure coding practices.

I have a developer background and had never even heard of CTF competitions until a couple of years ago. While that CTF focused on exploiting actual vulnerabilities the last 2 years have been a little more problem solving/developer focused making it more accessible to attendees of the conference. I am not a security professional nor very experienced with CTF competitions but I do love a good puzzle competition so I've been participating each year. 

So armed with my developer background and Duck Duck Go I foraged headlong into the challenges. A new challenge dropped at 6pm each day starting on December 27th.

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

## Challenge 3 - Esoteric Stuff - Easy

### Description
<pre>It's getting a bit esoteric now. **Ook**ay?!

....................!?.?...?....
...?...............?............
........?.?.?.?.!!?!.?.?.?.?!!!.
....................!.?.?.......
................................
!.................!.!!!!!!!!!!!!
!!!!!!!!!!!!!..?.?!!!!!!!!!!!!!!
!!!.............................
!.?.?.......!..?.?!!!!!!!!!!!!!!
!!!!!!!!!!!!!!!!!!!.?.?.!!!!!!!.
.?.?........................!.!!
!!!!!!!!!!!!!!!!!!!!!...!.?.....
..!.?.!..?.?....................
........!.!!!!!!!!!!!!!!!!!!!!!!
!!!!!...........................
....!.?...........!.?.!..?.?!!!!
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
!.?.?.......!..?.?..!...!.?.?.!!
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!.</pre>

### Hint
<pre>Have you heard of esoteric programming languages?
Look at the challenge description closely, too.</pre>

**Ook**ay. So this is some kind of programming language syntax. Looking at the description "Ook" is in bold which leads me to the Ook programming language which consists entirely of commands containing only the word Ook followed by a ".", "?", or "!". Let's do some simple find/replaces to get properly formed Ook:

<pre>Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook! Ook? Ook. Ook? Ook. Ook. Ook. Ook? Ook. Ook. Ook. Ook. 
Ook. Ook. Ook. Ook? Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook? Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. 
Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook? Ook. Ook? Ook. Ook? Ook. Ook? Ook. Ook! Ook! Ook? Ook! Ook. Ook? Ook. Ook? Ook. Ook? Ook. Ook? Ook! Ook! Ook! Ook. 
Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook! Ook. Ook? Ook. Ook? Ook. Ook. Ook. Ook. Ook. Ook. Ook. 
Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. 
Ook! Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook! Ook. Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! 
Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook. Ook. Ook? Ook. Ook? Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! 
Ook! Ook! Ook! Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. 
Ook! Ook. Ook? Ook. Ook? Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook! Ook. Ook. Ook? Ook. Ook? Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! 
Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook. Ook? Ook. Ook? Ook. Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook. 
Ook. Ook? Ook. Ook? Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook! Ook. Ook! Ook! 
Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook. Ook. Ook. Ook! Ook. Ook? Ook. Ook. Ook. Ook. Ook. 
Ook. Ook. Ook! Ook. Ook? Ook. Ook! Ook. Ook. Ook? Ook. Ook? Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. 
Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook! Ook. Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! 
Ook! Ook! Ook! Ook! Ook! Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. 
Ook. Ook. Ook. Ook. Ook! Ook. Ook? Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook! Ook. Ook? Ook. Ook! Ook. Ook. Ook? Ook. Ook? Ook! Ook! Ook! Ook! 
Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! 
Ook! Ook. Ook? Ook. Ook? Ook. Ook. Ook. Ook. Ook. Ook. Ook. Ook! Ook. Ook. Ook? Ook. Ook? Ook. Ook. Ook! Ook. Ook. Ook. Ook! Ook. Ook? Ook. Ook? Ook. Ook! Ook! 
Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook! Ook. </pre>

Again I'm lazy so I found someone who's already written an Ook interpreter in Python (http://kade-robertson.github.io/pythook forked here for Python 3 https://github.com/Brandon-J-Campbell/pythook) and run my input through it and there's the flag:

<pre>cm19-es0c-odeI-sfuN-c0de</pre>

## Challenge 4 - Espresso - Medium

### Description
<pre>Espresso. What else?</pre>

Attached file: https://github.com/Brandon-J-Campbell/ctf/blob/master/Espresso.class

### Hint
<pre>Peek into the .class file, and find out what it is doing.</pre>

Looks like we're diving into Java. Having some experience with Java I know that this likely is going to require us to decompile the class. I head over to http://www.javadecompilers.com/ and upload the file.

<pre><code>package com.hackinglab.ctf;
import java.io.PrintStream;

public class Espresso { public Espresso() {} private static String key = "Stringab";
  private static String cipher = "'>xgx47#)~Fp?8k4%IHsC9_a";
  
  public static void main(String[] paramArrayOfString) {
    if (paramArrayOfString.length != 1) {
      System.out.println("You must enter the flag.");
      System.exit(-1);
    }
    String str = paramArrayOfString[0];
    System.out.println(str);
    StringBuffer localStringBuffer = new StringBuffer();
    for (int i = 0; i < cipher.length(); i++) {
      localStringBuffer.append((char)(key.charAt(i % key.length()) - cipher.charAt(i) + 55));
    }
    if (localStringBuffer.toString().equals(str)) {
      System.out.println("Flag correct, well done!");
    } else {
      System.out.println("Dude, that's wrong!");
    }
  }
}</code></pre>

Looking at the code it looks like the program compares the input string to some kind of cipher text to validate the flag. This one is easy enough to reverse engineer as the cipher text "'>xgx47#)~Fp?8k4%IHsC9_a" is the flag and "Stringab" is used to decode it. The key line here being:

<pre><code>localStringBuffer.append((char)(key.charAt(i % key.length()) - cipher.charAt(i) + 55));</code></pre>

So I take the first key value "S" subtract the first cipher value "'" and add 55. So looking at http://www.asciitable.com/ I verified that "S" (83) - "'" (39) + 55 = 99 or "c". Knowing all the flags start with "cm19-" I know I'm on the right track. I modified the class to output localStringBuffer after the loop that generates it and there's the flag:

<pre>cm19-java-c0ff-eeba-be98</pre>