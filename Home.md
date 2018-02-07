# Welcome to the WebRFGateway wiki!

I've just posted the code I developed for my home automation hub. It takes in HTTP request and blasts out remote control signals such as Infrared and Radio specifically 433mHz used commonly for wireless home power control applications and smart switches.

Most of the code comes from other projects mDNS, Wifi-Manager, RCSwitch, IRRemote just to name a few. 

## Scanning Radio and IR Codes
At some point, you want to see the codes used by your existing remotes. To grab RF codes I'd recommend an Arduino Uno with a 433mHz receiver and the RCSwitch receiver demo programs. The RCSwitch uses PIN2 for data. For IR use an IR receiver module and the IRremote scanner example app. Cut and paste the codes you scan as even a single digit error in the codes will render them inoperative!

## RF Transmitter
The transmitters are 5V operation but the output is 3.3V so can be used directly with an ESP8266 board such as the NodeMCU or Wemos

## IR Transmitter
IR LEDs are fine but don't drive them directly with a microcontroller like and ESP8266. Use a transistor - you will get a workable range and not damage you microcontrollers! There are large 1W unit too if you need to "blast IR" in most cases a good power supply (use the VIN pin, not the 5V) directly driving the IR LED is essential.

## Range 
The stock antennas are not great - by design they work but the range is limited. For transmitting over larger areas purchase an antenna or make one from copper wire. I used some telephone wire that a BT engineer had left out near a junction box on the street. I fined one transmitter can cover 2 floors of a large house.

That said radio is unpredictable so if you see something odd don't assume radio reception is working in all places at all time, range and interference vary with location, weather, and other broadcasts including interference from electrical noise from nearby devices.

[Link to my post about DIY antennas](http://broadbandwheeze.blogspot.com/2017/06/improved-433mhz-transmitter-receiver.html) - all mine are homemade and work fine. I've just purchased some commercial RF units but the DIY ones and the cheap transmitters work fine!

## Background
Originally I purchased a Wemo switch and like that, I could automate things. While it worked as advertised but I did not like the proprietary nature of the device. Also, the cost £30 per socket in the UK would have meant > £300 for the AV room alone. I wanted to control devices around the house so a total bill of > £500 was not an option.

I had an AV room with TV, Amp, Subwoofer, centre speakers, front speaker, rear, etc. -all active so each individual speaker requires a dedicated main supply. I wanted the units off when not in use so I got some inexpensive remote control sockets and used these. This worked fine but after a while, the remote broke.

I wanted to automate things – ideally using my existing remote sockets - I purchased some cheap 433mHz transmitter / 
receiver boards 10 cost under $5 USD delivered,  wired a receiver to an Arduino Uno ran some code from the RCSwitch 
project and got the codes for my sockets.

I did look at projects like http://www.rflink.nl/blog2/wiring but these appeared to require religious levels of zeal for home automation frameworks and the cost of suggested hardware were high, largely due to the age of these great pieces of engineering, _you know like watching superhouse TV and think I could do that for a lot less money!_ Additionally, they took a config not code approach. I knew what I wanted - something small and simple with just a few lines of code. Able to run on an ESP8266 based board requiring only the minimum handful of cheap, basic components.
