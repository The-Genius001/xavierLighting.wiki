# Intro
This is for someone who is completely new to lighting. Good luck.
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

# Patching IRL
Heres how to patch a fixture on the EOS board.
* Step 1, enter the patching menu
> Press [TAB], then type 12 (this pulls up the menu)

Your screen should look like this: (the table may or may-not be filled out, but don't worry about that)

<img width="1728" alt="Screenshot 2025-05-06 at 2 52 06 PM" src="https://github.com/user-attachments/assets/91dec6c2-b290-4899-8c0c-33ec74cbf90c" />






