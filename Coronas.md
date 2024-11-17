# Explaination
Coronas were a feature present in old versions of SRB2, before the developers decided to take them out, for mostly unknown reasons.
However, thanks to the fun power of code, StarManiaKG _(me, hi)_ was able to bring them back, and add my own cool additions to them as well.

Coronas are meant to help add more depth and color to various maps.
While the dynamic lighting of the coronas isn't an available feature yet, the dynamic lighting effects help add drastically more depth as well, as the lights will illuminate the floor the surroundings around you.

Here are some pictures of them in action:
![](https://git.do.srb2.org/StarManiaKG/tsourdt3rd-assets/-/blob/main/github/coronas.png?ref_type=heads)
![](https://git.do.srb2.org/StarManiaKG/tsourdt3rd-assets/-/blob/main/github/coronas2.png?ref_type=heads)

# Adding Your Own
Now, you may be thinking: _"How can I add my own coronas?"_

...Wait, you aren't thinking that?<br>
Well, I don't care, I'm going to explain it to you anyway!

***

So, at the moment, using the power of SOC, you can add coronas to various objects on your maps!
You can only freeslot about **64** corona lights though, so be mindful of that.<br>

Additionally, there are several factors you need to keep in mind when creating a corona light. These are:

***

* **LIGHT** `(LIGHT_NUMBER)` - The number of the light you're adding. The freeslotted coronas start at 31, but if you want to replace an existing corona, you'll have to read some hardcode to understand the effects of replacing that given light.
* **TYPE** `(TYPE_NUMBER)` - The type of light you want this new corona light you're creating to have. There are several types, but for the sake of time, these are the ones you want to know most:<br>
  * _LIGHT_SPR_ `(TYPE_NUMBER 3)`, and
  * _ROCKET_SPR_ `(TYPE_NUMBER 19)`,
* **OFFSETX** `(AMOUNT)` - The X-Axis, or horizontal, offset of this corona. If things aren't exactly lining up, and it's not the developer's _(hi its me again)_ fault that things aren't lining up, you can use this to change the positioning a little bit.
* **OFFSETY** `(AMOUNT)` - The Y-Axis, or vertical, offset of this corona. If things aren't exactly lining up, and it's not the developer's _(i'm showing up a lot aren't i)_ fault that things aren't lining up, you can use this to change the positioning a little bit.
* **CORONACOLOR** `(BIG_OL_NUMBER_VALUE)` - This will be the color of your corona light.
  * It's supposed to be a RGBA color code, so I recommend you find your color, using a website [(for example, this one)](https://web-toolbox.dev/en/tools/color-converter), and then turning that hex code into a whole number by using a website [(maybe this one)](https://www.rapidtables.com/convert/number/hex-to-decimal.html?x=43FF64D9).
* **CORONARADIUS** `(REGULAR_OL_NUMBER_VALUE)` - This will be the radius, or horizontal size, of your corona light.
* **DYNAMICCOLOR** `(BIG_OL_NUMBER_VALUE)` - This will be the color of your corona's dynamic light, or the light that shows up on floors and various surfaces (once the feature is actually added).
  * Follow the `CORONACOLOR` steps, and you should be able to get a number value for this one too.
* **DYNAMICRADIUS** `(REGULAR_OL_NUMBER_VALUE)` - This will be the radius, or horizontal size, of your corona's dynamic light, or the light that shows up on floors and various surfaces (once the feature is actually added).
* **CORONAROUTINE** `(TEENY_TINY_NUMBER_VALUE)` - This will be the function that the corona will run before being rendered. If that function returns true, then it'll let the corona be added to the map, or otherwise, it won't be.
  * There's only one `CORONAROUTINE` right now, and that's `CORONAROUTINE 1`. This checks if the object that the corona is coming from happens to be a player.
* **CORONACOLORINGROUTINE** `(TEENY_TINY_NUMBER_VALUE)` - This will be the function that sets the corona's color. If that function returns true, then it'll change the color of the corona, or otherwise, it won't.
  * There's only one `CORONACOLORINGROUTINE` right now, and that's `CORONACOLORINGROUTINE 1`. This routine sets the corona's color to the color of the object that it's coming from.


***

With all that out of the way, now you're ready to make your own corona light in a SOC script!<br>
Because I'm nice, here's an outline of a basic SOC script that will help you add a corona light:

***

LIGHT 31<br>
TYPE = 3<br>
OFFSETX = 0<br>
OFFSETY = 0<br>
CORONACOLOR = 132312451<br>
CORONARADIUS = 45<br>
DYNAMICCOLOR = 132312451<br>
DYNAMICRADIUS = 20<br>
CORONAROUTINE = 0<br>
CORONACOLORINGROUTINE = 0<br>

LIGHT 32<br>
TYPE = 30<br>
OFFSETX = 0<br>
OFFSETY = 35<br>
CORONACOLOR = 132312999<br>
CORONARADIUS = 60<br>
DYNAMICCOLOR = 132312999<br>
DYNAMICRADIUS = 20<br>
CORONAROUTINE = 0<br>
CORONACOLORINGROUTINE = 1<br>


