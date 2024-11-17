# Explanation

The Jukebox is a feature that (for now) is exclusive to TSoURDt3rd.<br>
It allows you to play music from anywhere in the game, provided that you have the soundtest unlocked.

And, added in _Version 4.0_, you're able to add tracks to a specific page in the jukebox, allowing for better organization of tracks and coolness in general.<br>

This guide will show you how to utilize the features of the _STARParser_, a text parser added in _Version 4.0_ in order to add pages to the jukebox and add your custom tracks to these pages.

# Main Steps

For starters, you'll need to make a **_JUKEDEF_** lump in your mod. Whether you put it within a folder of your mod, or what-have-you, doesn't specifically matter, as long as you follow the normal SRB2 procedures when doing so.<br>

However, once you have your lump created, you'll need to make sure that you made a _MUSICDEF_ lump too, and you'll also need to ensure that the _MUSICDEF_ lump has the definitions of the music track lump that you want to modify the jukebox data for.

Once you have all of this, you'll want to be sure that the lump starts out with a "TSoURDt3rd" identifier and two brackets.<br>
It should look like this:
![](https://git.do.srb2.org/StarManiaKG/tsourdt3rd-assets/-/blob/main/github/starparser_jukedef.png?ref_type=heads)<br>

<br>
Now, you can start adding the data.<br>

Currently, there are only two data identifiers that you can use for a **_JUKEDEF_** file, and that's _**PAGETITLES**_ and **_LUMP_**.<br>
I'll go into each of them below.

### Important Notes
* Make sure to add semi-colons at the end of all your enclosures! This helps mark the end of a _STARParser_ section, and the script won't work without this token!<br>
* If you want easier reability, you can add comments too! Using `/* <insert random develtopment text here> */`, you can insert random text into your code that the parser won't read, allowing you to separate various sections of your code easily.

***
### PAGETITLES

When adding data to the _**PAGETITLES**_ identifier, make sure you create another bracket enclosure to hold the data in.<br>
Once done, you can now just start listing names for pages.<br>

Make sure you don't go too willy-nilly though! You can only have about 64 pages, and you need to make sure that you separate data with commas, and when you've added that last pesky page, don't forget to end that line with a semi-colon.

Your end result should look something like this:
![](https://git.do.srb2.org/StarManiaKG/tsourdt3rd-assets/-/blob/main/github/starparser_jukedef2.png?ref_type=heads)<br>

### LUMPS

Again, when adding data to the _**LUMPS**_ identifier, make sure you create another bracket enclosure to hold the data in.<br>
Once done, now you can start modifying jukebox lump data.<br>

When modifying jukebox lump data, you'll start off by first listing the name of the lump, following by a colon.
After doing that, you can modify the jukebox lump data by using various data identifiers.

So far, there's only one, but I'll list what it does:
* `jukeboxpage` - Sets the jukebox pages that the given lump will appear on.
  * You can list multiple pages too! Make sure to separate the specific page names with a colon.

Once you're done modifying jukebox lump data, you can end the line with a semi-colon, and if you haven't already, end the bracket enclosure by adding a `};`.<br>

Your end result should look something like this:
![](https://git.do.srb2.org/StarManiaKG/tsourdt3rd-assets/-/blob/main/github/starparser_jukedef3.png?ref_type=heads)<br>

***

And with that, you're finally done!<br>
Wasn't that easy?<br>

Because I'm nice, if you want just an entire _JUKEDEF_ pk3 already made for you, alongside the jukebox.pk3 that comes with, [here's a link to it](https://git.do.srb2.org/StarManiaKG/tsourdt3rd-assets/-/blob/main/extras/TSoURDt3rdJukebox_PennyTracks.pk3?ref_type=heads).
