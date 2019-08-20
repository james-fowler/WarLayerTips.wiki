Notes on Adaptive Layers

* The Adaptive Layers Threshold can make a significant difference - in general the lower the value, the more detail - and the longer the print time (although it still should be much faster than, say, straight 0.06 layers all the way through)
  - Default (as of Cura 4.2.1) is 200, but Warlayer can print well with much higher thresholds (280, 420, ...)
  - Some models may (according to Cura's estimates) actually print as fast or faster with a 0.15mm layers + Adaptive Layers at 420 (with some layers down to 0.05mm) than at plain draft 0.2mm layers.
* Adaptive Layers works by looking for Z-axis change in __any and every model__ on the build plate.  So - if you want to print multiple WarLayer parts at one time with Adaptive Layers, it is best to print multiple copies of the exact same model.
