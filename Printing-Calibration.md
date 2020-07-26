
There's really no substitute for learning to make your own profiles.   Shared recommendations explaining how certain settings like Adaptive Layers and Ironing can get you better, faster results are great, but there are a lot of settings (temperatures, speed, retraction, flow...)  that really come down to finding the sweet spot for your specific printer with a specific filament.  Even then, there are trade-offs (i.e. speed vs strength vs surface quality vs....) so that the "ideal" setting can vary for different prints even with the SAME printer and filament.  Takes time to learn all this stuff, but it's worth it - you'll rarely (and only then by blind luck) get the best results your printer is capable of until you do.

There is no perfect profile - over time you'll likely end up with a variety for different needs.  Here are just as few of the factors that can affect your choices:
* Filament : obviously (hopefully) you need different settings for different materials, like PLA vs PETG vs ABS vs... But even within the same material, there are variations (different colors, brands, batches, ...).  Also, filament storage - particularly the amount of moisture some filaments might absorb over time - can make a dramatic difference.  
* Printer : there are many different FDM printer designs, and they don't all react the same to profile settings.  Even two printers of the exact same model can react differently, because tolerances for mechanical (both manufacturing and wear over time) and electrical (limit switches, thermistors, ...) components in consumer grade products can be a bit loose.  Having your printer properly adjusted (bed level, proper belt tension, squared frame, ...) is also an important factor - settings can compensate for problems in some areas, but it's much easier when the printer is tuned up.
* Environment : Within the space your printer prints, um, within...  things like humidity, temperature, and airflow can impact your results.  Some types of filament (like ABS) are more sensitive than others, but any wide swings can potentially produce inconsistent results even with everything else (printer, filament, settings) staying the same.
* Setting Interactions : getting specific desired results from a profile, for example minimizing stringing, are often tied to a specific group of settings (in this case retraction),  but can also interact with other settings (layer height, temperature, flow, speed, ...).   Sometimes tuning one setting means you have to go back and re-adjust another one that controls something you had dialed in just the way you wanted - can feel like playing Whak-A-Mole.  
* Goals / Priorities : Getting a perfect print with the strength of billet machined titanium using cheap PLA in 60 seconds of print time would be wonderful.  Realistically, there are many desirable attributes of a 3D print which can impact your setting choices, and not all of them play well together.  You need to decide what's important for a given print, and if that's different than what you've done before it might be time for a new profile.   Example attributes :  print speed, surface quality, strength, minimized, filament use, accurate size / part fit, internal clarity with transparent filaments, ...


## Profile settings that need to be tailored to your printer and filament
These are the main settings that you need to understand, test, and adjust to find the right setting for your printer.  You need to get a feel for how these impact your prints.  

### Print Speed
### Temperature
### Flow Rate
[Quick flow calibration model](https://www.thingiverse.com/thing:1622868) 
### Cooling
### Retraction



## Profile settings that tend to work consistently once the others are right
These are settings that work more consistently across different printers and filaments, once the settings above have been dialed in.
### layer height
### adaptive layers
### wall/floor widths
### infill
### ironing
### horizontal expansion
### z-hop
