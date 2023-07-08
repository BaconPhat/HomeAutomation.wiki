Welcome to my Home Automation Page? Wiki? MANUAL! Woo!


This is my home automation journey.   Much as there are thousands of other README's or Wiki's or blogs etc. on this topic, I am simply sharing what I did, what worked for me, why I did things and most important how I did them.

# The Seed
am thrilled and intrigued with the idea of automation my home.  I played with a smart light switch for my front porch in the past, but I wanted to really wanted more.  I wanted to see what could be done and find out what automation could make my life better and the life of my family by eliminating daily, common annoyances we all face.

# Why?
What am I solving for?  Why do this at all?  More than just some nerdy playthings, I wanted to really make a positive impact on my family's life by eliminating some of the daily modern frustrating questions:

* Who's turn is it to empty the dishwasher?
* Why is the bathroom fan still on after 2 hours?
* Who’s turn is it to take out the trash?
* Are the kids awake or out of their rooms when they shouldn’t be?
* Are the lights on in the _______ room still on?
* Is the garage door closed?
* Is the laundry machine done?
* Is the laundry dryer done?
* Are the doors locked?
* When we go on vacation or some weekend excursion, can I simulate we are still home?

This is a small list of what I am solving for, or at least figure out a way to limit the frustration of some of these common challenges.

# Security
The first thing, always, you must keep in mind is home security.  This is not a “I hope my wifi password is not easy to break”, this is very much a “I hope no one war-drives past my house with an antenna inside a Pringles can and takes over my family’s way of being”.  Not to be daisy downer, and of course this is an extreme, but it is serious and needs to be first on the list.

Given all the easy gadgets out there like a Flipper Zero, I don’t want my Family’s safety to ever be an option to be at-risk.  That said, I do not have any automated security system or smart door locks. I want to make sure that someone must be physically present to be a risk, so that risk is met with overwhelming force of me in my boxers and my shotgun.  It’s my Family, I don’t mess around- binary state: risk/no risk.


# More guidelines than actual rules... (rules)
The guidelines were simple-
1. "The SA": This is guideline #1 in ANY home automation, if this guideline is not followed, the rest does not matter, you’re done reading this, move on with your life:
* SA = Spousal Approval- it’s all that matters
* Frustration Level = none. If this is violated, you’re done reading this, move on with your life.
* Neglect = If you’re spending more time on this than you are your spouse/Family, or the perception of or ‘I feel like you don’t spend time with me for this project you’re doing’, you’re done reading this, move on with your life.
2. Simple To Use: I needed anything I used to be simple for anyone in my family (non-nerdy wife and 5 kids of varying ages) or guests, to be able to operate anything simply and intuitively.
3. Anti-Ugly: I don't want to see ugly widgets on shelves or odd-looking light switches with multiple buttons on it, or disco-enabled light bulbs or anything that. I want my home to look like a home not a grade-school science fair. In this guideline, your spouse is the volcano, she will erupt, thus violating guideline #1.
4. Cost: I don’t have an extravagant budget. I don’t own a 3D printer, I don’t want to buy lots of little parts that may or may not work depending on the widgets mood.  I need things that I can order from an Amazon/Target/Walmart to get the job done without spending a fortune. I also wanted to save money- detailed later. 
5. Time: Time is the greatest cost, in my opinion the greatest commodity anyone has in our world of “instant”. I wanted something I can tinker with when I had time and if not working properly, the house comes to a stand-still, thus violating guideline #1.
6. TEST IT: This is critical, keep in mind the SA comes in two phases-
  1. Approval to add a thing.
  2. It’s been tested, it works, I have simulated kids using/trying to break the thing, it still works. Init.

If you cannot follow these guidelines, the likelihood of you enjoying this or expanding on this beyond what I have, may have you seeing Jesus sooner than anticipated.

# Approach
As detailed in Guideline #1, the SA is key to the rest of this project, really life, but I digress. Based on guideline #1, I was able to formulate the remaining guidelines.  This is critical that you get not only approval but some degree of buy-in from your Spouse. This allows for you to get some ‘tinker time’ and allows for a grace-period while testing, thus complying with guideline #1 and guideline #6.

If you’ve done any research at all, you have identified that you need widgets to do things, and a centralized orchestrator (hub) to communicate to/from the widgets.  These things all communicate through something called a protocol.  There are several, some you’re likely familiar with- wifi (the most common), ZWave, Zigbee and now Matter.  

## Centralized Orchestration (Hub)
I’ve tried multiple solutions:
* Open Source:  all-inclusive, Commercial 

## Protocols
1. Wifi: The most common- you likely have this in your home already, no need to purchase- win! I used nearly 50% of my widgets over wifi.
* Pro: 
  * Easy to deploy
  * No additional costs
* Con: 
  * If not hard wired into mains power (relays), is a massive cost in batteries, even if rechargeable.
  * Slow- some smart buttons are significantly slower to communicate using wifi
2. ZWave: This was a solid choice when I started in a previous home, but the switches were either ugly or really stood out from a standard switch, violating guideline #3. I liked the protocol as it is very secure, but it has very limited options in the home automation realm- read hard to find and expensive. This nearly always violates guideline #4.
3. ZigbBee: This is what the remaining 50% of my widgets are using.  The protocol is mostly secure, (dive into this on google, outside the scope of this article), the widgets have a super long battery life – up to a year using only a watch battery.  Most everything I have purchase for door contacts, humidity sensors, vibration sensors, smart buttons, etc. are all using the ZigBee.


# Lets Go Already!
For me, the project started very simply- How do I automate my front porch light? I tried timers in the past but that was a very static event, meaning if I set the timer for 6:00 PM, in the summer its 9:30 PM before sundown.  This wasted electricity, and during the winter, sundown is around 4:00 PM.  Same challenge with sunup. These variants in time make the static time set for the porch lights unusable for what I am trying to automate.  Yes, they do turn things on and off, but not really addressing the desired outcome.


