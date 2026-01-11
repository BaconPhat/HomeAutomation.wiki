# Modern, daily, home life challanges:
* Who's turn is it to empty the dishwasher?
* Why is the bathroom fan still on after 2 hours? You know how much it costs to heat this place???
* Who’s turn is it to take out the trash?
* Did I turn on/off the porch lights?
* Are the kids awake or out of their rooms when they shouldn’t be?
* Why are the lights in the _______ room still on?
* Is the garage door closed?
* Does the laundry need to be transfered?
* Is the laundry dryer done?
* Are the doors locked?
* When we go on vacation or some weekend excursion, can I simulate we are still home?
<br>
<br>

![Why?](https://github.com/BaconPhat/HomeAutomation/blob/main/wiki_imgs/Why.jpg)

# What am I solving for?  Why do this at all? 
More than just some nerdy playthings, I wanted to really make a positive impact on my family's life by eliminating some of, or at least figure out a way to limit the frustration of some of these common challenges.

I am simply sharing what I did, what worked for me, why I did things and most important how I did them.

I am not sponsored, I am not promoting specific devices, this is just sharing what I researched for what I was solving for. If you find this content useful, please consider: <br>
<a href="https://www.buymeacoffee.com/baconphat" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/default-orange.png" alt="Buy Me A Coffee" height="41" width="174"></a>

# What this Isn't
This is to show you have I did things and set things up that work really well! This is however, NOT a source of how to complete any wireing in your home, use of your appliances, or favorability toward any products. All homes are different, given location and region. I only share how I did my work, living in the United States of America. I have done no sodering, programming of firmware, or anything along those lines. I needed someting that made sense and can be done repeatedly fit for purpose.

<hr>
<hr>

<br>
<br>

![Security](https://github.com/BaconPhat/HomeAutomation/blob/main/wiki_imgs/Security.jpg)
# Security
The first thing, always, you must keep in mind is home security.  This is not a “I hope my wifi password is not easy to break”, this is very much a “I hope no one war-drives past my house with an antenna inside a Pringles can and takes over my family’s way of being”.  Not to be daisy downer, and of course this is an extreme, but it is serious and needs to be first on the list.

Given all the easy gadgets out there like a Flipper Zero, I don’t want my Family’s safety to ever be an option to be at-risk.  That said, I do not have any automated security system or smart door locks. I want to make sure that someone must be physically present to be a risk, so that risk is met with overwhelming force of me in my boxers and my shotgun.  It’s my Family, binary state: risk/no risk.

<br>
<br>
<br>
<br>

![Security](https://github.com/BaconPhat/HomeAutomation/blob/main/wiki_imgs/Guidelines_Than_Actual_Rules.jpg)
# Guidelines than actual rules... (rules)

1. "The SA": This is guideline #1 in ANY home automation, if this guideline is not followed, the rest does not matter, you’re done reading this, move on with your life:
   - SA = Spousal Approval- it’s all that matters
   - Frustration Level = none. If this is violated, you’re done reading this, move on with your life.
   - Neglect = If you’re spending more time on this than you are your spouse/Family, or the perception of or ‘I feel like you don’t spend time with me for this project you’re doing’, you’re done reading this, move on with your life.
1. Simple To Use: I needed anything I used to be simple for anyone in my family (non-nerdy wife and 5 kids of varying ages) or guests, to be able to operate anything simply and intuitively.
1. Anti-Ugly: I don't want to see ugly widgets on shelves or odd-looking light switches with multiple buttons on it, or disco-enabled light bulbs or anything that. I want my home to look like a home not a grade-school science fair. In this guideline, your spouse is the volcano, she will erupt, thus violating guideline #1.
1. Cost: I don’t have an extravagant budget. I don’t own a 3D printer, I don’t want to buy lots of little parts that may or may not work depending on the widgets mood.  I need things that I can order from an Amazon/Target/Walmart to get the job done without spending a fortune. I also wanted to save money- detailed later. 
1. Time: Time is the greatest cost, in my opinion the greatest commodity anyone has in our world of “instant”. I wanted something I can tinker with when I had time and if not working properly, the house comes to a stand-still, thus violating guideline #1.
1. TEST IT: This is critical, keep in mind the SA comes in two phases-
    - Approval to add a thing.
    - It’s been tested, it works, I have simulated kids using/trying to break the thing, it still works. Init.
1. Least Cloudy: As much locally controlled as possible.  I want to unplug my internet connection and my house remain smart. This allows for the most control, locally stored data and speed.  One challenge is speed with something like Alexa using a zigbee device is latency between when I have an event trigger, to go out to the internet, Jeff Bezos monitoring my house, provide a response, then the action happen.

If you cannot follow these guidelines, the likelihood of you enjoying this or expanding on this beyond what I have, may have you seeing Jesus sooner than anticipated.

<br>
<br>

![Approch](https://github.com/BaconPhat/HomeAutomation/blob/main/wiki_imgs/Approch.jpg)
# Approach
As detailed in Guideline #1, the SA is key to the rest of this project, really life. Based on guideline #1, I was able to formulate the remaining guidelines.  This is critical that you get not only approval but some degree of buy-in from your Spouse. This allows for you to get some ‘tinker time’ and allows for a grace-period while testing, thus complying with guideline #1 and guideline #6.

If you’ve done any research at all, you have identified that you need widgets to do things, and a centralized orchestrator (hub) to communicate to/from the widgets.  These things all communicate through something called a protocol.  There are several, some you’re likely familiar with- wifi (the most common), ZWave, Zigbee and now Matter. Lets walk through the three components

<br>
<br>

![Hub](https://github.com/BaconPhat/HomeAutomation/blob/main/wiki_imgs/HomeAssistant.jpg)
# Centralized Orchestration (Hub)
I’ve tried multiple solutions:

## Main Hubs:
* Commercial: Alexa, Google Home, Apple HomePod
* Purpose-buit: Hubitat, Google Nest Hub
* Open Source:  openHAB, Home Assistant

## Sub Hubs:
You name it, they've got it. Any widget you buy, with any protocol you want to use, will offer or denote 'requires hub'. So far, I have been doing exactly what I wanted each widget to do, without purchasing any additional hubs.

## Overall Choice
The winner by a wide margin for me is **Home Assistant**.  

### Commercial
With Google sunsetting their Nest line, this is a reminder that my smart home needs to be mine, not some corporation that makes a business decision to change something and render my home non-functional.  I've had no interest in Amazon vaccuming up my personal life with Alexa.  Google Home has the same fate.  Commercial is out.

### Purpose-built
Hubitat being the only real purpose built, on-prem solution was my first IoT device. Hubitat is not easy, it’s very limited in functionality, also limited device interoperability, as of Q3 2023.

### Open Source.
I played with openHAB for roughly 15 minutes, hard pass.  It was not very clear on how it works; the device list is nearly non-existent and the functionality is challenging.  This left Home Assistant.

I’ve been using Home Assistant for nearly a year now, and I have been more than thrilled with it.  Its intuitive, there are hudrends of thousands of community members, many many YouTube channels from newb to black belt. The vast ocean of devices supported and very detailed functionality.

The supported device library continues to grow, and Home Assistant is still activly being developed with monthly releases and sub-releases during the course of the month. Upgrading is increadibly easy (point and click), no requirment to know how to code, all GUI driven.  Fantastic win! 

Now that I’ve chosen Home Assistant, running on a dedicated RaspberryPi 4, I’m ready to start sorting out communication and bits ‘n bobs.  I would strongly encourage you to look into Home Assistant’s multiple deployment options, I may be going to a container deployment this year, jury is still out.

**Note:** I will not be going into any detail on how to deploy Home Assistant, as this is already well documented for all the various deployment menthods available.

<br>
<br>

# Protocols 
1. Wifi: The most common- you likely have this in your home already, no need to purchase- win! I used nearly 60% of my widgets over wifi.
   - Cost: $$
   - Pro: 
     - Easy to deploy
     - No additional costs (likely)
   - Con: 
     - If not hard wired into mains power (inside a wall outlet/light box/plugged in), is a massive cost in batteries, even if rechargeable.
     - Slow- some smart buttons are significantly slower to communicate using wifi. I ditched mine for ZigBee.
2. ZWave: This was a solid choice when I started in a previous home
   - Cost: $$$$
   - Pro:
     - Very secure - fantastic protocol, used in government use cases
   - Con:
     - Switches were either really expensive, ugly or really stood out from a standard switch. This violates guideline #3.  
     - Devce types/availabillity have very limited options in the home automation realm. This nearly always violates guideline #4.
3. Zigbee: This is what the remaining 40% of my widgets are using.  The protocol is mostly secure, (dive into this on google, outside the scope of this article). Most everything I have purchase for door contacts, humidity sensors, vibration sensors, smart buttons, etc. are all using the ZigBee.
    - Cost: $$
    - Pro:
      - The widgets have a super long battery life, up to a year using only a watch battery!
      - VERY easy to setup
      - Universal - Zigbee is the protocol, no need to buy 'the required hub'. The hub does offer some benifits, but I can pair any ZigBee device wihout any issues of loss of functionality.
    - Cons:
      - Without the hub, currently, you cannot upgrade the firmware over the air. Possible miss on any bug fixes.  Thus far, no issues to report.
4. Bluetooth/NFC:
These protocols are present, have been a around for a while, but they lack 'mesh' like communication

## Honerable Mention
There are several other protocols- Matter, Thread, etc. but they are all still 'emerging', and are just now being made available from device manufacturers. They are still rough to work with, where as the four above have been around for nearly a decade+.

<br>
<br>

# Hardware I use
All of these are listed as part of the native Devices & Services built into Home Assistant, so you don't have to download extras or drivers or anything not already part of the base install.
<details>
  <summary>Click here to expand the list</summary>

* [RaspberryPi 4](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/), if you can find it the 8GB board
* [Aquara](https://www.aqara.com/us/products.html)
  * Door and Window Sensor
  * Motion Sensor
  * Temperature and Humidity Sensor
  * Water Leak Sensor
  * Vibration Sensor
  * Mini Switch
* [Apple TV 4K](https://www.apple.com/apple-tv-4k/) (both 1st and 2nd Generation)
* Broadlink
  * RM4 Pro
  * RM4 mini
* Honeywell - This does violate the Guidelines, it is Cloud only, but nearly all thermistats are Cloud only.
* Logitech Harmony Hub & Remote
* "On the Air" neon-like sign [from Amazon](https://www.amazon.com/gp/product/B07DBQ5DL9/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&th=1)
* Plex Server
* [Shelly](https://www.shelly.cloud/en-us/products/shop#unfiltered) (And lots of them)
  * Shelly 1-UL
  * Shelly 1PM-UL
  * Shelly 2.5 UL
  * Shelly Plus Plug US
  * Shelly Door Window 2
  * Shelly Gas CNG
* [TP-Link Kasa Smart Light strip](https://www.amazon.com/dp/B09QBD5J7S/ref=twister_B0BTNN85SF?_encoding=UTF8&th=1)
* [Unifi Network Equipment](https://www.ui.com/) - I am not listing my equipment here for security reasons.  I am using a certal manager, not Cloud, and several cameras and wifi equipment.
* [Zigbee Dongle](https://sonoff.tech/product/gateway-and-sensors/sonoff-zigbee-3-0-usb-dongle-plus-p/)

</details>

<br>
<br>

# Automations Index
This is a list of all the automations I have in my home. I keep this current to make sure I have a blueprint of what I'm doing.
**Key:**
* :no_entry: = Busted, needs attention
* :construction: = Under construction, I'm playing with this still, no impact to family.
* :white_check_mark: = Working and Active in my home
* :evergreen_tree: = Seasonal, works but disabled until needed.
<br>

| State | Challenge Level |  Name |
|-------|-----------------|-------|
| :white_check_mark: | Entry | [Alerts - Cell Phones - Charge me!](#cell-chargeme) |
| :white_check_mark: | Advanced | Alert - Door Opened - Younglings (Story below) |
| :white_check_mark: | Intermediate | Alert - Front Door Motion Detection <br> (video notification to phones, TV and Theater Projector) |
| :white_check_mark: | Entry | Alert - Garage Service Door Ajar |
| :white_check_mark: | Entry | Alert - Gas Detected (Natrual Gas) |
| :construction: | Entry |  Alert - Laundry - Dryer |
| :construction: | Entry |  Alert - Laundry - Washer |
| :white_check_mark: | Entry |  Alert - Low battery level detection |
| :white_check_mark: | Entry |  Alert - Master Therm - Below 55 |
| :white_check_mark: | Entry |  Alert - Ranbow Time |
| :white_check_mark: | Entry |  Bathroom Fan - Basement - Left On |
| :white_check_mark: | Entry |  Bathroom Fan - Basement - Shower Humidity |
| :white_check_mark: | Entry |  Bathroom Fan - Elaina - Left On |
| :white_check_mark: | Entry |  Bathroom Fan - Elaina - Shower Humidity |
| :white_check_mark: | Entry |  Bathroom Fan - Master - Left On |
| :white_check_mark: | Entry |  Bathroom Fan - Master - Shower Humidity |
| :white_check_mark: | Entry |  Bathroom Fan - Master - Water Closet - Left On |
| :white_check_mark: | Entry |  Bathroom Fan - Powder - Left On |
| :white_check_mark: | Entry |  Bathroom Fan - Toby_Leo - Left On |
| :white_check_mark: | Entry |  Bathroom Fan - Toby_Leo - Shower Humidity |
| :white_check_mark: | Entry |  Bedroom - Master - Magic Button -Lights |
| :evergreen_tree: | Entry | Christmas Lights - Off |
| :evergreen_tree: | Entry | Christmas Lights - Windows On |
| :white_check_mark: | Entry | Coach Lights - On |
| :white_check_mark: | Entry | Coach Lights - Off |
| :white_check_mark: | Advanced | [Kitchen - Dishwasher (Who's turn is it, clean or dirty?)](#dishwasher) |
| :white_check_mark: | Entry | Kitchen - Magic Button - Dishwasher Dirty |
| :white_check_mark: | Entry | Study - Lighting |
| :white_check_mark: | Intermediate | Study - Magic Button - Camera Hot |
| :white_check_mark: | Intermediate | Study - Magic Button - On the Air |
| :white_check_mark: | Intermediate | Theater - Lights - Full Brightness |
| :white_check_mark: | Intermediate | Theater - Movie - Browsing |
| :white_check_mark: | Intermediate | Theater - Movie - Done |
| :white_check_mark: | Intermediate | Theater - Movie - Playing |
| :white_check_mark: | Intermediate | Theater - Movie - Startup |
| :white_check_mark: | Intermediate | Thermostats - Winter - Daytime |
| :white_check_mark: | Intermediate | Thermostats - Winter - Evenings |
| :white_check_mark: | Advanced | Vacation Simulator |

<br>
<br>

# Projects

<a id="cell-chargeme"></a>
## Alerts - Cell Phones - Charge me!
**Summary:**
My kids consistantly forget to charge their phones before school.  This automation reminds them the night before school, at 7:30, to plug in their phones!



<a id="dishwasher"></a>
## Dishwasher - Dirty/Running/Clean
**Summary:**
This is likly the most common issue at home - _"Are the dishes clean?"_, or _"Who's turn is it to do the dishes?"_.

<details>
  <summary>Click here to expand Dishwasher - Dirty/Running/Clean</summary>
<br>

### Overview
Here's the end result for the automation- keep in mind, I have a dumb washer, no wifi or connectivity in any way.
Beginning state of dishes: Dirty.

1. Load the dishwasher
    - Trigger: Door contact opened, Home Assistant keeps record of 'state' of the dishwaster, verifies its _"Dirty"_ automation.  The LED light strip glows red for 5 seconds to visually indicate the dishes are dirty.  This is repeated every time the door is opened until the dishwasher has been run.
1. Start dishwasher with whatever setting you use- I don't monitor state of the dishwasher (because its a dumb dishwasher, no wifi/connectivity.) I only monitor its power draw.
    - Trigger: Smart plug provides watts used. Once the smart plug exceeds 40 watts, Home Assistant triggers the _"Running"_ automation. The LED light strip glows a running color change between white and blue.
1. Once the dishwather cycle(s) are complete, the watts drop to around 2 (+/-). 
    - Trigger:  the _Clean_ automation. Things get interesting here- I have Home Assistant hold state: Dirty/Running/Clean, and list of kids.  It also has a 'scene', which assigns color to the LED strip.  Once the dishwasher Clean has completed, Home Assistant determines the name of the kid, and their chosen associated color. So the LED now begins alternating between Green (done) and the associated Kid color. This way no one can argue who's turn it is (or limits the arguments)

### Hardware Used
- Shelly smart plug
- Aquara door contact
- TP-Link LED strip

#### Hardware Setup, Step 1:
Using your door sensor, pair the door sensor to Home Assistant. 

### Step 1 - Create Helpers

You will need to create what Home Assistant calls 'Helpers'. These will be used to track state of your automation.

  - Dishwasher Status List:
    1. **Settings** -> **Devices  & services** -> **Helpers**.
    1. Lower-right corner, click **Create Helper**.
    1. Scroll down, and select **Dropdown**
    1. Enter a name, I used _Dishwasher Status List_.
    1. Choose an icon if you would like.
    1. Add the following options- one item per line, less the bullet points:
        * Clean
        * Dirty
        * Running
    1. Click **Create**
    1. Click on the Helper you just created, then in the upper right hand corner click the cog icon to open the settings.
    1. You will see Home Assistant has assigned an Entity ID, please make note of this as you will be using it in the automation.
    1. For ease in the future, assign an _Area_ if you haven't already.
    ![Dishwasher_Status_List](https://github.com/BaconPhat/HomeAutomation/blob/main/wiki_imgs/Dishwasther_Status_List.jpg)

  - Kids List:
    1. Lower-right corner, click **Create Helper**.
    1. Scroll down, and select **Dropdown**
    1. Enter a name, I used _Kids List_.
    1. Choose an icon if you would like.
    1. Add the following options- one item per line, less the bullet points:
        * Kid 1
        * Kid 2
        * Kid 3
    1. Click **Create**
    1. Click on the Helper you just created, then in the upper right hand corner click the cog icon to open the settings.
    1. You will see Home Assistant has assigned an Entity ID, please make note of this as you will be using it in the automation.
    1. For ease in the future, assign an _Area_ if you haven't already.

### Step 2 - Create Scenes
You will need to create what Home Assistant calls Scenes. These can be a collection of devices and entities, in an existing state - "Kitchen light, on" for example. For this automation, I wanted to make sure each Kid has an associated color that the LED light strip can illuminate. So, Kid 1 has Orange, Kid 2 has Purple, Kid 3 has Blue. That way when the dishwasher cycle is complete, you can see the light flashing between Green and "Kid Color X".
 1. **Settings** -> **Auomations and Integrations** -> **Scenes**.
 1. Lower-right corner, click **Create Scene**.

### Step 3 - Create Automation
FINALLY! Time to put it all together.  For now, for where I'm at in this journey, I created 3 different automations. In my mind, this simplified the automations and any troubleshooting I needed to do.  I'm certain some black-belt Home Assistant would be able to put this all together in one go, but I'm not there yet, nor do I plan to. I know my willingness to figet and my Family's willingness to put up with it (sort of guideline #1).
#### Automation 1: Dirty
 1. **Settings** -> **Automations and Integrations**.
 1. Lower-right corner, click **Create automation**.
 1. Select **Create new automation**.
 1. Trigger: 


</details>
<br>
<br>

## Porch Lights Timers

**Summary:**
This is where Home Assistant started its use in my home. For me, the project started very simply- how do I automate my front porch light?

<details>
  <summary>Click here to expand Porch Light Timers </summary>
<br>

**Challenge:**
I have tried timers in the past but that was a very static event, meaning if I set the timer for 6:00 PM, in the summer its 9:30 PM before sundown.  This wasted electricity, and during the winter, sundown is around 4:00 PM.  Same challenge with sunup for the seasons. These variants in time make the static time set for the porch lights unusable for what I am trying to automate.  Yes, they do turn things on and off, but not really addressing the desired outcome.

**Solution:**
I was able to install a Shelly 1 in the wall, set Home Assistant to follow the sun, and set trigger for sunset, turn lights on.

**How I did it:** Tomorrow.

</details>