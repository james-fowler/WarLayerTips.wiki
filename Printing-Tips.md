
Unlike the majority of printable 3D source files out there, WarLayer parts will typically "just work" in most FDM printers  without supports or any need for finicky settings in your slicer.  You don't need supports and you very rarely *need* to change from the default settings.  (Note that this is for **FDM** printers, [resin is trickier](Resin-Tips))

That said, there are reasons you might choose to adjust things a bit.  In a perfect world, we could have it all: 
* highest possible print quality
* highest possible print speed
* super strong parts
* minimal cost (filament use)
* no needs for special setup
* foolproof, 100% reliable printing

Because WarLayer parts are specifically designed and optimized for support free FDM printing, you get a real head start on the last two, although the others don't get along well.  Higher quality and detail usually means longer print times.   Reducing filament use often results in weaker parts.   You'll need to make some choices for settings based on your priorities.

You can see pictures demonstrating the results from different settings on the [Example Settings page](Example-Settings).

## Layer Height : Quality vs Quantity

Both the resulting level of detail and the time it takes to print are directly tied to layer height.  More (smaller) layers mean more detail and higher quality.  But the amount of time to print each layer doesn't change much (and actually sometimes increases if you want the very best quality possible),  so more layers means longer print time. 

One interesting way to try and get better quality without as high of a penalty in printing time is the use of [Adaptive Layers](Adaptive-Layers).  This is a feature in some slicing software (it's under "Experimental Settings" in Cura 4.2.1) that will vary the height from layer to layer based on how much change is happening between layers on the Z axis.  It will switch to smaller layers when needed for curves and details (like rivets), but use thicker layers for areas with little change along the Z axis.  This happens to work particularly well with a lot of WarLayer parts.  For more info, check out the [Adaptive Layers](Adaptive-Layers) page.

You can get an idea of the impact Layer Heights and Adaptive Layers have on the print quality by looking at the pictures in the (Example Settings page)[Example-Settings].

## Material use : Strength vs Cost

...

## Reliability 

...

