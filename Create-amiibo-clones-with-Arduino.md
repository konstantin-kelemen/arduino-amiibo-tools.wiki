Probably the cheapest way of making amiibo clones.

Amiibos are the NFC-enabled figurines and cards manufactured by Nintendo. There is a lot of games for Wii U and Nintendo 3DS which use amiibo in a number of ways. [Learn more about amiibo on Nintendo site](http://www.nintendo.com/amiibo/what-is-amiibo)

Nowadays there is more and more games appear which annoyingly ask the player to buy new figurines. It's more comfortable and fun to play! — they say. Other games went even farther and don't work without amiibos at all.

If you're a collector and don't mind spending 10-15 bucks on another figurine then you can stop reading right here. This article might be interesting for more practical and thrifty readers who would like to get familiar with amiibo but don't want to spend a lot of money on a collection of certainly beautiful but pretty useless things the main purpose of which is to collect dust on shelves.

And probably you're trying to protect your amiibo figurines so hard that you don't want to touch them at all. Then this article may be useful for you! You will be able to make the exact copies of your figurines and play with them, while the originals are kept in a safe!

Interested? Then let's do it!

First let's check that we have all the tools required:

*   [Arduino](http://s.click.aliexpress.com/e/UNZN3f6) and [NFC shield](http://s.click.aliexpress.com/e/27qjqrR). There is also a [bundle](http://s.click.aliexpress.com/e/7QFaEmy) and an [ultimate kit](http://s.click.aliexpress.com/e/RRnUrVR)
*   [Some wires](http://s.click.aliexpress.com/e/EaIy3vv) to conveniently connect Arduino to the NFC module
*   [Blank NTAG215 NFC tags](http://s.click.aliexpress.com/e/AaIUZny) — one per amiibo figurine
*   [My Arduino sketches for amiibo management](https://github.com/konstantin-kelemen/arduino-amiibo-tools)
*   [Arduino library for the NFC shield](https://github.com/miguelbalboa/rfid)
*   Amiibo dump in bin format
*   Encryption/decryption key for the dump editing (it is usually not linked directly but easily found by googling "Use this to Encrypt your custom Amiibo NTag pastebin")

## Getting the NFC tag UID

First let's find all the required info on the NFC tag which we want to write the amiibo dump into.

Use the Dumpinfo sketch which comes with the NFC shield library in order to get the NFC tag UID.

Run the sketch and put the card on the reader:

![Tag UID](http://games.kel.mn/wp-content/uploads/2017/01/Screen-Shot-2017-04-27-at-7.35.25-PM.png)

In my case, the UID is `0403482AE33E81`

## Getting the amiibo dump

Now it is required to dump the amiibo figurine that we have. Dumps from the Internet are suitable too. Usually you can find them by googling "Amiibo BINs".

I made an Arduino sketch to make amiibo dumps which is called `Dump_amiibo`. It's enough to upload it into Arduino and put the figurine on the reader. In a few seconds the dump will appear on the screen. Just copy it into a hex-editor and save the resulting file. In this example I called mine as `Chibi-Robo.dump.bin`.

## Decoding, editing, and encoding the dump

Now prepare the dump to be written to the tag.

Go to [https://games.kel.mn/amiibo](https://games.kel.mn/amiibo), pick your dump, the key then specify the UID of the blank tag. Press "Submit".

On the next page you will get the code of the dump made specifically for your tag.

## Writing the dump into the NFC tag

Now this code should be pasted into the `Write_amiibo` Arduino sketch.

Copy the results into the sketch:

![Write_amiibo sketch](https://games.kel.mn/wp-content/uploads/2017/01/write-scetch-paste-here-en-918x1024.png)

Run the sketch, put the tag, wait till the writing process is finished.

After you see the _"Write finished! Now please take your Amiibo card away!"_ message it is safe to take the tag away.

## Results

If all the steps were performed correctly then your amiibo clone is ready!

![Pwned!](https://games.kel.mn/wp-content/uploads/2017/01/pwned.png)

## Update Apr 24, 2017

As more and more people ask for support of PN532 NFC board, I decided to make sketches for it. In order to do so, I need to order a board and some blank tags to test it with. Currently you can buy a [board](http://s.click.aliexpress.com/e/UNFIaea) for $10.27 and [20 tags](http://s.click.aliexpress.com/e/NfMFMBq) for $13.49, including shipping. If you like the idea and want to help me with it, click the "Donate" button below. As soon as I get an amount required I will remove the button and post an update here. I will also make the sketches available one week earlier to those readers who donated money to the project.

## Update Apr 30, 2017

Redditor ShoGinn released a companion script for this article! It greatly simplifies the process and helps you to avoid unnecessary mistakes and wasted tags! Check for more info: [Companion script to simplify amiibo cloning with Arduino](http://games.kel.mn/en/companion-script-to-simplify-amiibo-cloning-with-arduino/)

## Update May 1, 2017

Thanks to the previously released script, now there is a hassle-free online tool at [https://games.kel.mn/amiibo](https://games.kel.mn/amiibo) which will help you to prepare your dump super fast! The article has been edited in order to reflect this change.

## Update May 4, 2017

Thanks to kind donations of several people, the required amount has been collected just in few days! I'm ordering the required equipment and starting work on sketches for PN532 module. The donation button has been removed but you still can support this site buying tags and other things from the links below or by donating with a button on the sidebar. I will keep this post updated with all the details on the future developments.

## Update May 11, 2017

The [online tool](https://games.kel.mn/amiibo) has been updated! It now displays the output in a popup window, which is more convenient and takes less time. There is also the "Copy to Clipboard" button to make it even easier! Please share your experience with the updated tool in the comment section. Thanks!

Sources:
[Making Amiibo NTAG215s — GBATemp.net](http://gbatemp.net/threads/making-amiibo-ntag215s.413050/)
[NTAG213/215/216 datasheet](https://www.nxp.com/documents/data_sheet/NTAG213_215_216.pdf)
[bkifft's amiiscript.sh](https://gist.github.com/bkifft/c6fa52dc39e29b85cb2787ac6dd633ed) 

# Buying Guide

### Arduino Ultimate Bundle
<img src="https://games.kel.mn/wp-content/uploads/2017/01/arduino-ultimate-kit-e1492372352893.jpg" height="250" width="250">

Comes with all the devices needed plus a few extras for your future projects!

![AliExpress](https://games.kel.mn/wp-content/uploads/2017/04/ali_logo-e1491998401760.png) [$42.48](http://s.click.aliexpress.com/e/RRnUrVR)

![ebay](https://games.kel.mn/wp-content/uploads/2017/04/ebay_logo-e1491998365806.png) [$45.11](https://rover.ebay.com/rover/1/711-53200-19255-0/1?ff3=4&toolid=11800&pub=5575281919&campid=5338058367&mpre=http%3A%2F%2Fwww.ebay.com%2Fitm%2FAdeept-RFID-Starter-Leaning-Kit-for-Arduino-UNO-R3-with-Guide-Book-Processing-%2F231677303113%3Fhash%3Ditem35f10b1949%3Ag%3AkxEAAOSwTapV4rAVH)

### Arduino with NFC module combo
<img src="https://games.kel.mn/wp-content/uploads/2017/01/Arduino-and-shield-bundle-e1492372593366.jpg" height="250" width="250">

All the needed devices in one convenient bundle

![AliExpress](https://games.kel.mn/wp-content/uploads/2017/04/ali_logo-e1491998401760.png) [$13.50](http://s.click.aliexpress.com/e/7QFaEmy)

![ebay](https://games.kel.mn/wp-content/uploads/2017/04/ebay_logo-e1491998365806.png) [$15.99](https://rover.ebay.com/rover/1/711-53200-19255-0/1?ff3=4&toolid=11800&pub=5575281919&campid=5338058367&mpre=http%3A%2F%2Fwww.ebay.com%2Fitm%2FFreenove-RFID-Kit-for-Arduino-Uno-R3-Detailed-Tutorial-IC-Card-Reader-Writer-%2F301999862446%3Fhash%3Ditem46509832ae%3Ag%3AxUgAAOSwkl5Xc4bQ)

### Arduino Uno
<img src="https://games.kel.mn/wp-content/uploads/2017/04/arduino-uno-r3.jpg" height="250" width="250">

Latest revision, USB cable included

![AliExpress](https://games.kel.mn/wp-content/uploads/2017/04/ali_logo-e1491998401760.png) [$3.90](http://s.click.aliexpress.com/e/UNZN3f6)

![ebay](https://games.kel.mn/wp-content/uploads/2017/04/ebay_logo-e1491998365806.png) [$4.48](https://rover.ebay.com/rover/1/711-53200-19255-0/1?ff3=4&toolid=11800&pub=5575281919&campid=5338058367&mpre=http%3A%2F%2Fwww.ebay.com%2Fitm%2FArduino-Genuino-UNO-R3-Compatible-ATmega328P-ATmeg-a16U2-with-USB-cable-%2F381610506954%3Fhash%3Ditem58d9c23aca%3Ag%3AkQQAAOSw8LJXHD1w)

### NFC module
<img src="https://games.kel.mn/wp-content/uploads/2017/04/nfs-module-e1491994910508.jpg" height="250" width="250">

Reads and writes NFC tags

![AliExpress](https://games.kel.mn/wp-content/uploads/2017/04/ali_logo-e1491998401760.png) [$4.10](http://s.click.aliexpress.com/e/27qjqrR)

![ebay](https://games.kel.mn/wp-content/uploads/2017/04/ebay_logo-e1491998365806.png) [$2.27](https://rover.ebay.com/rover/1/711-53200-19255-0/1?ff3=4&toolid=11800&pub=5575281919&campid=5338058367&mpre=http%3A%2F%2Fwww.ebay.com%2Fitm%2Ffor-Arduino-M5-RC522-MFRC-522-RFID-Radiofrequency-NEW-Inducing-Reader-Sensor-%2F252386514224%3Fhash%3Ditem3ac3689530%3Ag%3AaJgAAOSwHJhXM3ib)

### Wires
<img src="https://games.kel.mn/wp-content/uploads/2017/04/arduino-wires-e1492000084596.jpg" height="250" width="250">

Conveniently connect Arduino with NFC module

![AliExpress](https://games.kel.mn/wp-content/uploads/2017/04/ali_logo-e1491998401760.png) [$2.98](http://s.click.aliexpress.com/e/EaIy3vv)

![ebay](https://games.kel.mn/wp-content/uploads/2017/04/ebay_logo-e1491998365806.png) [$2.80](https://rover.ebay.com/rover/1/711-53200-19255-0/1?ff3=4&toolid=11800&pub=5575281919&campid=5338058367&mpre=http%3A%2F%2Fwww.ebay.com%2Fitm%2F120pcs-20cm-2-54mm-Male-Female-Jumper-Wire-Dupont-Cable-for-Arduino-3-Models-%2F272205683660%3Fhash%3Ditem3f60b91bcc%3Ag%3AqXsAAOSwsN9XCH-H)

### 10 NTAG215 NFC tags
<img src="https://games.kel.mn/wp-content/uploads/2017/01/Tags10.jpg" height="250" width="250">

Just enough to start

![AliExpress](https://games.kel.mn/wp-content/uploads/2017/04/ali_logo-e1491998401760.png) [$3.32](http://s.click.aliexpress.com/e/iEIyB6I)

![ebay](https://games.kel.mn/wp-content/uploads/2017/04/ebay_logo-e1491998365806.png) [$6.57](https://rover.ebay.com/rover/1/711-53200-19255-0/1?ff3=4&toolid=11800&pub=5575281919&campid=5338058367&mpre=http%3A%2F%2Fwww.ebay.com%2Fitm%2F100-x-NTAG215-Amiibo-NFC-Card-Blank-Written-For-Nintendo-Switch-NS-Play-Gift-CA-%2F322509106665)

### 20 NTAG215 NFC tags
<img src="https://games.kel.mn/wp-content/uploads/2017/01/Tags20.jpg" height="250" width="250">

If you don't want to run out of tags too soon

![AliExpress](https://games.kel.mn/wp-content/uploads/2017/04/ali_logo-e1491998401760.png) [$7.80](http://s.click.aliexpress.com/e/AaIUZny)

![ebay](https://games.kel.mn/wp-content/uploads/2017/04/ebay_logo-e1491998365806.png) [$13.03](https://rover.ebay.com/rover/1/711-53200-19255-0/1?ff3=4&toolid=11800&pub=5575281919&campid=5338058367&mpre=http%3A%2F%2Fwww.ebay.com%2Fitm%2F100-x-NTAG215-Amiibo-NFC-Card-Blank-Written-For-Nintendo-Switch-NS-Play-Gift-CA-%2F322509106665)

### 50 NTAG215 NFC tags
<img src="https://games.kel.mn/wp-content/uploads/2017/01/Tags50.jpg" height="250" width="250">

A fair amount of blank tags

![AliExpress](https://games.kel.mn/wp-content/uploads/2017/04/ali_logo-e1491998401760.png) [$14.70](http://s.click.aliexpress.com/e/aiybmyN)

![ebay](https://games.kel.mn/wp-content/uploads/2017/04/ebay_logo-e1491998365806.png) [$32.43](https://rover.ebay.com/rover/1/711-53200-19255-0/1?ff3=4&toolid=11800&pub=5575281919&campid=5338058367&mpre=http%3A%2F%2Fwww.ebay.com%2Fitm%2F100-x-NTAG215-Amiibo-NFC-Card-Blank-Written-For-Nintendo-Switch-NS-Play-Gift-CA-%2F322509106665)

### 100 NTAG215 NFC tags
<img src="https://games.kel.mn/wp-content/uploads/2017/01/Tags100.jpg" height="250" width="250">

That's a lot of amiibos!

![AliExpress](https://games.kel.mn/wp-content/uploads/2017/04/ali_logo-e1491998401760.png) [$23.20](http://s.click.aliexpress.com/e/6q7uNJM)

![ebay](https://games.kel.mn/wp-content/uploads/2017/04/ebay_logo-e1491998365806.png) [$64.74](https://rover.ebay.com/rover/1/711-53200-19255-0/1?ff3=4&toolid=11800&pub=5575281919&campid=5338058367&mpre=http%3A%2F%2Fwww.ebay.com%2Fitm%2F100-x-NTAG215-Amiibo-NFC-Card-Blank-Written-For-Nintendo-Switch-NS-Play-Gift-CA-%2F322509106665)