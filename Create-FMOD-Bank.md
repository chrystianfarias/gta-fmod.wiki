Let's start working on the [FMod Studio project](https://drive.google.com/file/d/1Le1Nh_OTquiBk2hFRU5NLBEsu887-5Nt/view?usp=sharing). The example in the 
SDK provides the Tatuus FA01 project.

![](https://lh3.googleusercontent.com/pw/AM-JKLWehZ7gU21WX5dXMHfFHJlER0xefr_gHZliRTQ8wXAutXjCJbh3P6rrMFoDQWcWkK1eW0-xEyeViHf03WXs6HzTfM78btSQ9K_QxSvIZEp4IDgxrbQhGl5dZAUw4E0IodfncA6Mwfb4Yle-IDQyKM8=w182-h482-no?authuser=0)

In the Event list there's a parent folder named **cars** that is
mandatory in order to make the sound bank working once built. 
It is necessary that the car's events folder is equal to the bank
file name located in `modloader/GTAFmod/banks` path. Ex.: `modloader/GTAFmods/banks/ks_nissan_gtr.bank`

For a better understanding, we suggest to start from the exterior
engine samples. The operation is very easy: each sample is
triggered in the rpms parameter and needs an autopitch automation related to their own natural rpm reference. Volume between engine load and coast is made by a throttle volume
curve.

The other events basically work in the same way. Experiment
with the provided example project, the operation is very intuitive.

The events used by **GTAFmod** for now are: `backfire_ext`, `engine_ext` and `gear_ext`.
