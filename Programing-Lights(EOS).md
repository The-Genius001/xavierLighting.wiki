# Intro
This is for someone who is completely new to lighting. Good luck. 

This is for a lighting board such as an ION, if your on a laptop, its almost the same, with a few changes.
# Concepts to understand
## DMX
DMX is one of the key components to lighting. DMX is grouped into 512 values. Each grouping is called a universe. Some lighting boards have many universes of control, while others have one. Inside each universe is the set of 512 values. These values are called addresses. Each address can represent any type of value. This value could be how bright the light is, or what color.
## Channel
In a lighting console, fixtures are defined as channels. One channel can be any kind of fixture, and can use as many addresses as it needs. A standard source 4, uses one address. This one address controls how bright the light is, or intensity. Something like an color changing led light, uses 4 addresses. Address 1 will control the intensity of the light, addresses 2-4 will control the color. Something like a moving light could use 60 or 80 channels of control.
## Patching
Patching is assigning addresses to a channel. Lets say you want channel 16 to be a source 4. You have pluged the fixture into address 20. The board needs to know where to send the data from channel 16 to, so you tell it in the patch. You would then patch channel 16 to address 20, allowing the console to understand where to send the data.

# The EOS Interface

<img width="1728" alt="Screenshot 2025-05-06 at 2 55 06 PM" src="https://github.com/user-attachments/assets/9a3fa6a9-5e55-48bb-9d74-e33f582ce30e" />

## Green
This bar on top has extra functions
 
<img width="204" alt="Screenshot 2025-05-06 at 3 00 47 PM" src="https://github.com/user-attachments/assets/0b066a5c-14c2-4911-bafd-13d46373a146" />

This is in the top left of the display. The monitor icon when clicked, allows for a new creation of a tab.
The buttons after it labeled 1, 2, 3, are different views. You can have different sets of tabs in each view.

<img width="381" alt="Screenshot 2025-05-06 at 3 03 50 PM" src="https://github.com/user-attachments/assets/d37b7cea-689c-45e9-9fd7-d9b8baac2ceb" />

This shows the current showfile you are in

<img width="507" alt="Screenshot 2025-05-06 at 3 04 27 PM" src="https://github.com/user-attachments/assets/60ba0644-587e-40ed-a46b-4f0ef7a3d3a7" />

Parked channels shows you your parked channels
The wand will bring up a magic sheet of your choice (we will talk about this later)
The icon to the right of the wand brings up moving light controls (we will talk about this later)
The camera takes a screen shot
The icon of squares shows the pop up keyboard (only on a laptop)

## Red 
This is the tab window. This window displays the current tab you have open. Its just like a internet browser. Your tabs are located the bottom of the window. To create a new tab, press the plus. Tabs can also be switched and created by holding tab, and typing the tab number.

## Blue
This section normaly displays the console options, and file write settings. This section can also change if a tab is open that needs to display other information. For example the patch tab changes this to show settings for fixtures. It can always be reset to its default state by pressing the [DISPLAY] key.

## Purple
This section acts as an extension of you encoders. It allows for selection of many different parameters. Pressing one of the buttons adds that parameter to the command line. This section can also change based on what tab you have open, and can be reset by pressing [DISPLAY].

## White
This is the command line. It displays what commands you have currently typed in.

## Other 
The bar inbetween the command line and the purple and blue sections is a direct extension of the encoders, and when pulled up (Press the up arrow on the bar) displays more controls for your encoders.


# Eos things to know
Here are a couple things to know before you start learning EOS
## Sneak
This allows for channels do be released from the programer (reset to there default state)
To do this, press [SNEAK] and hit enter.
## Clear
The [CLEAR] key allows for the command line to be cleared.

* [SHIFT] [CLEAR] will clear the whole command line
* [CLEAR], its like the backspace or delete key on a keyboard.

# Creating a new shofile

Locate "file" in the blue section of the user interface. Press it

Press "New"

Follow the prompts


# Patching IRL
Heres how to patch a fixture on the EOS board.
* Step 1, enter the patching menu
> Press [TAB], then type 12 (this pulls up the menu)

Your screen should look like this: (the table may or may-not be filled out, but don't worry about that)

<img width="1728" alt="Screenshot 2025-05-06 at 2 52 06 PM" src="https://github.com/user-attachments/assets/91dec6c2-b290-4899-8c0c-33ec74cbf90c" />

Your command line will either say "Patch Address", or "Patch Channel". This tells you what patching mode your in. Channel patching lets you patch channels to addresses. Address patching allows you to patch addresses to channels. These do the same thing, just in different ways. To switch modes, press the [FORMAT] button.

## Patching Channels
To patch a channel to an address, type the channel number, at, then the address you want the fixture patched to.

## Patching Addresses
To patch an address to a channel, type the address , then at, then the channel to patch to. This is useful for fixtures with one address, and less useful for fixtures with multiple addresses.

## Patching basics
Lets patch a basic fixture. Enter the channel mode. If you are not in it, press the [FORMAT] key. Then type "40" (This is the channel number), "at" , and "100" (This is the start address). You have now patched channel 40 as a dimmer fixture going to address 100. A dimmer fixture is a fixture such as a source 4. This fixture has one parameter, intensity. Lets say you have an LED fixture on address 356. You want it to be patched to channel 90. To patch this fixture, type "90", "at", "356" This creates a dimmer fixture at address 356. The problem now is this LED fixture is an ETC Colorsource Spot, which has eight addresses. These addresses are the 8 addresses after its start address, which is 356. This fixture uses addresses 356, 357, 358, 359, 360, 361, 362, 363, 364,

<img width="1725" alt="Screenshot 2025-05-08 at 11 14 42 AM" src="https://github.com/user-attachments/assets/e96eddeb-1658-40a4-9b2f-1bf3306ef124" />

Press the fixture type of the channel. This is located in the image above.

<img width="1725" alt="Screenshot 2025-05-08 at 11 16 00 AM" src="https://github.com/user-attachments/assets/c691b57f-c412-4c5a-afe3-1dd9f598140d" />

Press the search button highlighted in the picture above. (The grid above the button displays the current fixtures in the show you are in.)
Now type "Colorsource Spot V" Select the fixture with the name. "Colorsource Spot V". Now the board will give you options. Each option is a diffent mode the fixture could be in. A one channel mode would just have intensity. Modes with more channels give you more control over the fixture. In this example, the fixture is in a 8 channel mode, which gives you the most control over the light. Select the 8 channel mode (it is also called direct)

Hit enter.

You have now patched an led fixture which uses more than one address.
To exit, hold [TAB], and press 1.

# Controlling lights
Now that you have lights in your patch, you now need to control your fixtures. 

## Basic lighting control (Intensity only)
To control lighting intensity select the channel of the fixture you want to control. This can be done by typing the channel you would like to control into the command line. For this example, lets use the LED fixture patched earlier. This fixture is on channel 90. 
* Type "90" into the command line. 
* Hit enter.
 
Now you have the fixture selected. 
This is the same for all channels, just type the channel number, and hit enter.

Now to set the intensity of the light, either;

* type `at [intensity]` (replace intensity with a value of brightness between 0-100)

* use the encoder wheel on the right of the board to bring up the intensity of the fixture.

Congrats, now you have turned on a light.


## Multi fixture selections
Some times you need to select multible fixutres. To do this, use the thru, +, and - keys above the keypad. 
### THRU
The [THRU] key allows you to select a group of fixtures in sequental order.

Example: `Chan 1 thru 15`
This selects channels 1 through 15.

### +
The [+] key allows for the adition of fixtures to your list.

Example: `Chan 1 + 18`

This selects channels 1 and 18

This command can also be used in conjunction with other selection modifiers. 

Example `Chan 1 thru 5 + 21 thru 25`

This selects channels 1 through 5, and 21 through 25.

### -
The [-] key can be used to remove fixtures from your selection.

Example:
`Chan 1 thru 10 - 8`

This selects fixture 1 through 10, but removes 8 from the selection.

## Controlling fixtures with other parameters.
Lets select channel 90, and bring it up to full intensity.
The command would look like this:

`Chan 90 at 100'

You might have the light plugged in and set up for this demonstration, but maybe not. If not, the color the light is outputting right now is white. This fixture is an ETC Colorsource Spot V, which has 5 diodes. (RED, GREEN, BLUE, LIME, INDIGO) Unlike your computer monitor, or standard color changing led from amazon, some theatrical lights have extra diodes to fill in gaps in the color spectrum. This allows for more control over color output, and more color in areas where other fixtures would not be able to produce color. 

Lets say that you want to to be a deep red. To do this, press the button [COLOR] near the encoders. Now on your encoder screen , and on your main screen (right above the command line), the color selection will be visible.  Now on the encoders you will have the colors Red, Lime, Green, Blue, and if you press the [COLOR] key again, Indigo. To get a deep red, use the encoders to bring down every value except the red value. Now the color output of the fixture is a red.

Other fixtures use the page sections of the encoders, such as form, focus, image, and shutter. Most of these are for moving lights.

## Recording to cues
Now that you have data in the programer, its time to write this data to a cue. To do this, set a fixture to a value so that the progamer has data to write.

## Tracking and non-tracking
Lighting consoles have two kinds of modes, tracking and non tracking. Tracking consoles will only change a value in a cue when you tell it. For example, if a fixture in cue 1 is at 100, it will not be set to its default value (which is 0) unlsess you tell it to be at 0. So in cue 2, even though you did not write this fixture to 100, it will be at 100, until you tell it otherwise. This is the most common type of programing. Non tracking consoles (also called cue only) will not track data through cues. If you write a fixture at 100 in the first cue, and do not write it in the next, it will be at 0.

Tracking cues (The grey values were not stored, but carried through the cue)

![image](https://github.com/user-attachments/assets/cfa5ab17-e99d-4705-9d93-df1f8703f3f2)

In a non-tracking cue the grey values would be zero.

In EOS, the default record mode is tracking, but it can be set to non tracking (Called cue only in EOS) by pressing [CUEONLY - TRACK]. This will switch the default mode of tracking to cue only which will result in values from this cue being non tracking.

## How to Record cue
* Build your cue by setting fixtures to values you would like to record.

* Press [RECORD ONLY] / [RECORD] (Record only will only record the fixtures you have selected (Yellow border), while Record will record every fixture in the patch.

* now you have writen a cue, keep in mind this is tracking, so unless you tell the board to turn off a light, it will not.

* Now you keep creating scenes and write them cues.











