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

## Challenge 5 - Krafty Kat - Hard

### Description
<pre>Krafty Kat implemented an RSA encryption. Can you spot a weakness, and decrypt the flag?</pre>

Attached files: https://github.com/Brandon-J-Campbell/ctf/blob/master/flag.enc and https://github.com/Brandon-J-Campbell/ctf/blob/master/key.pem

### Hint
<pre>Perhaps this guy (https://en.wikipedia.org/wiki/Euclid) can help you?</pre>

Sigh. Ok first hard one. So we know it's RSA encryption. We get the encoded text in flag.enc and a public key in key.pem. We also know it's weak. I'll confess I needed help with this one. I researched the way RSA public keys can be reverse engineered if you can get the factors. I figured out that the modulus was this in decimal format:

<pre>258536048570605626988915097172641057803353415992887757589736645808726151727194085610744190012322229640908553929414833022731988789391928353742297595957524280335918484224592037842886381777837922164216258913020883767452162759055614423529478656392491416399318604362756647059576165428708885769576577464120568116338612287783043168328279883802253392551292712278925133675758884573430117126518137049529478694956180472120065649305066144792948879520988172974401270565515875720597321219813209954571652637983550511681618170361995093036165713586725018263017699754932627926751512891645482818654590419836934782173099306176053375927411</pre>

I plugged that number info into http://factordb.com/index.php only to discover that the number is a prime. From this point you just need to create the private key and decode the text which is admittedly not something I knew how to do. Ended up getting directed to this Java class which was posted to https://github.com/Ganapati/RsaCtfTool by someone who was doing this challenge. 

<pre><code>import javax.crypto.BadPaddingException;
import javax.crypto.Cipher;
import javax.crypto.IllegalBlockSizeException;
import javax.crypto.NoSuchPaddingException;
import java.io.File;
import java.io.IOException;
import java.math.BigInteger;
import java.nio.file.Files;
import java.security.InvalidKeyException;
import java.security.KeyFactory;
import java.security.NoSuchAlgorithmException;
import java.security.PrivateKey;
import java.security.spec.InvalidKeySpecException;
import java.security.spec.RSAPrivateKeySpec;

public class Main {

    public static void main(String[] args) throws NoSuchAlgorithmException, NoSuchPaddingException, InvalidKeySpecException, InvalidKeyException, IOException, BadPaddingException, IllegalBlockSizeException {
        // get modulus and exponent via openssl rsa -in key.pem -pubin -noout -text
        BigInteger n = new BigInteger("258536048570605626988915097172641057803353415992887757589736645808726151727194085610744190012322229640908553929414833022731988789391928353742297595957524280335918484224592037842886381777837922164216258913020883767452162759055614423529478656392491416399318604362756647059576165428708885769576577464120568116338612287783043168328279883802253392551292712278925133675758884573430117126518137049529478694956180472120065649305066144792948879520988172974401270565515875720597321219813209954571652637983550511681618170361995093036165713586725018263017699754932627926751512891645482818654590419836934782173099306176053375927411");
        BigInteger e = new BigInteger("65537");
        BigInteger d = e.modInverse(n.subtract(new BigInteger("1")));

        RSAPrivateKeySpec spec = new RSAPrivateKeySpec(n, d);
        PrivateKey key = KeyFactory.getInstance("RSA").generatePrivate(spec);

        Cipher cipher = Cipher.getInstance("RSA/ECB/NoPadding");
        cipher.init(Cipher.DECRYPT_MODE, key);

        byte[] cipherText = Files.readAllBytes(new File("flag.enc").toPath());
        byte[] clearText = cipher.doFinal(cipherText);

        System.out.println(new String(clearText));
    }
}</code></pre>

At least I know how to generate a private key from a given n and d now. Anyway run our encoded flag through the decoder and there you go.

<pre>cm19-rRRr-SSSs-AaaA-f41l</pre>

* NOTE: The RsaCtfTool was updated a couple of days later to solve this when the modulus is prime.

## Challenge 6 - Dot Nutcracker - Medium

### Description
<pre>Can you crack this nut? Find the right password and make the binary reveal the flag!</pre>

Attached file: https://github.com/Brandon-J-Campbell/ctf/blob/master/Cracker.exe

### Hint
<pre>If you think you have the right password, but the binary crashes, something small is missing. Take a closer look!</pre>

This one is a Windows executable and I don't have a Windows VM setup. I tried cracking it with Mono but wasn't getting anywhere. I could run the binary which asked for a password to reveal the flag but that was as far as I got. So I set up a VM. Installed Visual Studio Community Edition and the ILSpy extension which decompiled the binary. Once I had the code I was able to get the password "acrackeradaykeepsthedoctoraway" but that crashed the program. There was a trick in the code that the actual password to reveal the flag was "acrackeradaykeepsthedoctorawa" without that last "y". Entering that as the password resulted in the flag:

<pre>cm19-NuSS-kn4c-kker-GamE</pre>

## Challenge 7 - Capture the Falg - Easy

### Description
<pre>This falg is easy to catch, isn't it?

criSdmetio1AUdW9dP3n----</pre>

### Hint
<pre>fa
lg</pre>

Excited for an Easy one after the last couple. Not sure if there's a name for this but it was obvious that the cm19- which starts the flag were characters 1, 6, 11, 16, and 21. If we stack the characters 5 on a row we get:

<pre>criSd
metio
1AUdW
9dP3n
----</pre>

Reading down the columns we get the flag:

<pre>cm19-reAd-itUP-Sid3-doWn</pre>

## Challenge 8 - Ghost Text - Hard

### Description
<pre>Ghost text is ... invisible!</pre>

Attached file: https://github.com/Brandon-J-Campbell/ctf/blob/master/ghost_text.txt

### Hint
<pre>AA_AAA_ = 01001</pre>

Initially opening this file in a browser didn't really help much:

<pre>​In​ ​folk​l​or​e​, ​a​ g​hos​t​ is ​the​ ​s​oul​ or​ s​p​ir​it​ ​o​f a​ dea​d​ pe​r​son​ ​or​ ani​m​al ​that ​ca​n​ a​pp​e​ar t​o t​h​e​ l​ivin​g​.​ I​n​ ​gh​o​st​l​o​re, ​gh​o​st​ d​e​s​cr​ipti​o​ns​ vary​ ​wid​el​y,​ from​ ​inv​is​i​bl​e ​pre​sence​s to l​if​el​ike​ vi​si​ons​.​</pre>

After opening it in vim though I was on to something:

![](https://github.com/Brandon-J-Campbell/ctf/blob/master/GhostTextVim.png)

The hint clued me in pretty quick that we needed to convert the text between the `<200b>` (invisible spaces) to the binary code represented in the hint. After doing that I realized the resulting binary was 24 bytes long and precisely the length of the flag. Quick conversion to ASCII codes and we get the flag:

<pre>cm19-r34d-btwn-theC-HARS</pre>

## Challenge 9 - The Parrot - Hard

### Description
<pre>Can you find the hidden parrot?</pre>

Attached file: https://github.com/Brandon-J-Campbell/ctf/blob/master/parrot.pdf

### Hint
<pre>Opening the file with a tool other than a PDF viewer, could be helpful.</pre>

Opening the file reveals it to be password protected. First thing I did was open the file in a hex editor and examined it. It admittedly took me too long to spot the clue:

<pre><< /Title this is not the flag >>
<< /Authors: charlie romeo alfa charlie kilo echo romeo >></pre>

I realized that the Authors tag was using the NATO phonetic alphabet (https://en.wikipedia.org/wiki/NATO_phonetic_alphabet). The password was "cracker". I used pdftk to remove the password protection since viewing the PDF file in a normal viewer didn't reveal anything. I ran the file through an image extractor and found the flag embedded in a hidden image.

<pre>cm19-p0ll-ywan-acr4-Cker</pre>

## Challenge 10 - Unicorn! - Easy

### Description
<pre>Ain't a CTF without a unicorn!</pre>

Attached file: https://github.com/Brandon-J-Campbell/ctf/blob/master/unicorn.svg

### Hint
<pre>Open the file with an appropriate editor.</pre>

This one is easy enough. The SVG file has 2 layer. Get rid of the top layer and you get:

<img src="https://github.com/Brandon-J-Campbell/ctf/blob/master/unicorn-layer.svg?sanitize=true">

<pre>cm19-V3ct-ors4-FLaG-FUN!</pre>

## Challenge 11 - Danger Zone - Medium

### Description
<pre>Can you enter the danger.zone, and find the flag?

Service listening on:

whale.hacking-lab.com:5553

Note: this is NOT about the web site danger.zone!</pre>

### Hint
<pre>Find out what service is listening on the port. nmap could be helpful for this kind of fingerprinting.</pre>

NMAP it is. I run:

<pre>nmap -p 5553 -A -T4 whale.hacking-lab.com</pre>

<pre>Starting Nmap 7.70 ( https://nmap.org ) at 2019-01-20 13:55 EST
Nmap scan report for whale.hacking-lab.com (80.74.140.188)
Host is up (0.21s latency).
rDNS record for 80.74.140.188: urb80-74-140-188.ch-meta.net

PORT     STATE SERVICE VERSION
5553/tcp open  domain  ISC BIND 9.9.5 (Debian Linux 8.0 (Jessie))
| dns-nsid: 
|_  bind.version: 9.9.5-9+deb8u16-Debian
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 43.97 seconds</pre>

Ok so some research tells me that we have a DNS lookup service running at that location. I tried various things with nslookup but wasn't getting anywhere. I learn of a different DNS tool called "dig". After learning how to direct DNS lookups to a specific server I ran the following:

<pre>dig @whale.hacking-lab.com -p 5553 danger.zone -t AXFR</pre>

<pre>; <<>> DiG 9.10.6 <<>> @whale.hacking-lab.com -p 5553 danger.zone -t AXFR
; (1 server found)
;; global options: +cmd
danger.zone.		604800	IN	SOA	danger.zone. admin.danger.zone.danger.zone. 2 604800 86400 2419200 604800
danger.zone.		604800	IN	NS	ns.danger.zone.
cm19-d4ng-rwil-lrob-Insn.danger.zone. 604800 IN	A 10.0.13.37
ns.danger.zone.		604800	IN	A	10.0.0.2
danger.zone.		604800	IN	SOA	danger.zone. admin.danger.zone.danger.zone. 2 604800 86400 2419200 604800
;; Query time: 424 msec
;; SERVER: 80.74.140.188#5553(80.74.140.188)
;; WHEN: Sun Jan 20 14:00:47 EST 2019
;; XFR size: 5 records (messages 1, bytes 193)</pre>

The flag is in the results.

<pre>cm19-d4ng-rwil-lrob-Insn</pre>
