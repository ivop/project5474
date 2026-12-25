# Reverse Engineering Documentation

1. [Decapsulation](#decapsulation)
2. [Imaging](#imaging)
3. [Stitching](#stitching)
4. [Delayering](#delayering)
5. [Annotation](#annotation)
6. [Schematization](#schematization)
7. [Understanding](#understanding)
8. [Links](#links)

___
## Decapsulation

Most methods are described in detail on [the siliconpr0n wiki](https://siliconpr0n.org/wiki/doku.php?id=decap:start).
Note that many methods are **very dangerous**!
If you still decide to work with H2SO4 or HNO3, make sure you use a fume hood.
If you don't have access to one and decide to use strong acids anyway, go outside, and still wear a _full face mask with acid gas cartridges_.
A single drop in your eye may instantly blind you, and inhaling even a whiff of the fumes can cause severe lung damage.
Even if you think you were safe, hours later you can still die of fluid buildup in your lungs (non-cardiogenic pulmonary edema).
Be very careful!

Luckily a new method was found on the interwebs, and seems to be a lot less dangerous, and that is Colophony.
Colophony, also known as rosin or Greek pitch, is a solid resin obtained from pine trees and other conifers.
It is brittle and translucent at room temperature (ranging from pale yellow to dark amber or black) and melts when heated.
You can buy colophony online through specialty resin, craft, incense, and chemical suppliers, as well as general marketplaces like eBay and Amazon, and musical instrument shops.
Make sure it is pure colophony, and not a mixture.

Here's a short video of [@EvilmonkeyzDesignz](https://www.youtube.com/shorts/WX0XZiBIDp4) dissolving an IC in pure pine gum rosin.

Steps:
* Get rosin, preferably a yellow translucent variant, so you can clearly see when the package is dissolving.
* Heat the rosin up to 275-325 degrees celcius in a test tube with a heat gun, or in a beaker on a hotplate. Do this outside!
* Wait 25-90 minutes. This heavily depends on the thickness of the epoxy. You might grind it down first with a dremel or sander to reduce cooking time.
* Pick out the die with tweezers, or empty the tube/beaker in an empty non-plastic container.
* Rinse the die in lukewarm aceton. This dissolves the resin.
* Depending on the amount of resin used, you can re-use it for a second or third decap.

___
## Imaging

For imaging you need a metallurgic microscope with a decent camera attached, or you can use a DLSR camera with a metallurgic objective directly.
Budget "1000x" digital microscopes on Amazon and AliExpress will not suffice. They have poor (plastic) lenses, a small sensor (couple of MP if you are lucky)
and curved view where the edges are blurry, which ruins stitching. They might work for a quick overview, not detailed inspection.

Plan:
* Olympus E-420 Four-Thirds camera, flange distance is 38.67 mm
* 10x 0.25 NA or 20x 0.40 NA 160/0 metallurgic objective with a standard RMS thread (20.32mm), avoid 160/0.17
* RMS-to-M42 adapter (~5mm)
* M42 Extension tubes, helicoid, standard 3-ring set, and 50mm extension tube (~105-110mm)
* M42 to Four-Thirds (4/3) adapter (**not** micro four-thirds)
* Vertical stand for camera
* XY-Z micrometer stage
* Maybe DIY coaxial beam splitter and LED light

Cheaper:
* Olympus E-420 Four-Thirds camera
* 40mm-150mm and 14mm-42mm kit lenses
* 58mm (male) - 58mm (male) Macro Coupler Reverse Adapter Ring

Then connect as camera : 150mm : ring : 14mm for circa 10.71 times magnification. Proven to work correctly without visible vignetting.
Working distance is 3.87 cm so there's plenty of room for lighting from the side.

For a cheap copy stand (professional options are €200,= and up), you can get a DIY kit from [dold-mechatronk](https://www.dold-mechatronik.de/Reprostativ-V5-Bausatz)
or build one yourself from (scrap) pieces of wood, like this:

[![](img/wooden-copy-stand-thumb.jpg)](img/wooden-copy-stand.jpg)

The shape is the same as [this aluminium](reprostativ-copy-stand-v5-instructions.pdf) version.
I happened to have the steel angles already, and some scrap wood from an old project.
The only thing I bought was the DM-55 Quick Release Plate, which is screwed to a _separate_ piece of wood so it can be freely moved up and down and clamped with a steel screw clamp.
Final adjustment to focus is done with DM-55.
The only thing still needed is a 40mm XYZ stage, which'll set me back around €100-€150.

___
## Stitching

Use Hugin.
To stitch microscope images of a decapsulated integrated circuit (IC) die in Hugin, use Expert mode with Mosaic translation optimization (X/Y) rather than standard spherical panorama alignment.
Because the microscope stage moves the flat silicon die beneath a stationary lens, standard yaw and pitch rotations will warp the image.
Ensure your microscope tiles have 30% to 50% overlap and fixed manual exposure/white balance so Hugin can match repeating silicon structures.

[Stitching Microscope image using Hugin](https://derekdvleung.wixsite.com/main/post/stitching-microscope-images-using-hugin)

___
## Delayering

Check Robert Baruch's notes on [delayering](procedure/delayering.md)

Really stay away from using pure HF, unless you are absolutely sure what you are doing. It'll work faster, but is extremely dangerous  because it causes both severe local tissue destruction and life-threatening systemic fluoride poisoning. Unlike many other acids, fluoride ions penetrate deep into tissue and bind calcium and magnesium, which can damage bone and disrupt heart rhythm, leading to death.

Using H2O2 + HCl to etch away metal is pretty safe. I have done it multiple times in the past and it was my go-to-method for etching PCBs before Chinese board houses appeared. It's clean. The amount of chlorine gas produced during delayering will be much lower than during the etching of a medium sized PCB. Still, do it outside!

___
## Annotation

Most pages on decapsulation around the internet focus on MOSFETs, and often specifically CMOS logic.
When trying to understand Robert's traces, it took me a while to realize that most of the 74xx families (x,L,S,LS) are not build with MOSFETs at all, but they use NPN [Bipolar Junction Transistors]( https://en.wikipedia.org/wiki/Bipolar_junction_transistor) (BJT). Configured with the base and collector tied together they function like a diode.

Here's both of them captured in the same image (from 5406 TI 8615):

<img src="img/BJT-1.png" width=256> &nbsp;&nbsp; <img src="img/BJT-2.png" width=256> &nbsp;&nbsp; <img src="img/BJT-3.png" width=256>

Red is an N region and corresponds to the collector. Blue is a P region and corresponds to the base of the transistor. Green is an N region and corresponds to the emitter.

Here's a cross-section:

<img src="img/npn-bjt-cross-section.png" width=256>

Baruch did not specifically draw the n+ region under the collector, but if you look closely, it's there in the original image.

An example of my 5420 NS 8830 annotation:

<img src="img/BJT4-1.png" width=256> &nbsp;&nbsp; <img src="img/BJT4-2.png" width=256> &nbsp;&nbsp; <img src="img/BJT4-3.png" width=256>

Maroon (dark red) is the n-well, bright red is the n+ collector region. Blue is the p-well, which is the base of the transistor, and green are four n+ emitter regions.

Diodes are not necessarily a full transistor with base and collector tied together. Below is a separate p-well to create a P-N junction. The n+ region is shared with the transistor:

<img src="img/BJT+Diode-1.png" width=256> &nbsp;&nbsp; <img src="img/BJT+Diode-2.png" width=256> &nbsp;&nbsp; <img src="img/BJT+Diode-3.png" width=256>

In the 5420 die, resistors are formed as p-type diffusions inside an n-type region (epitaxial island).
For clarity, they are drawn in brown here, though physically they use the exact same lightly p-doped diffusion layer as the NPN transistor bases.

<img src="img/Resistors.png" width=256>

In other IC processes, diffused resistors can also be formed by an n-doped diffusion inside a p-well or directly within a p-type substrate.

___
## Schematization

___
## Understanding

___
## Links

[Siliconpr0n Wiki](https://siliconpr0n.org/wiki/doku.php?id=start)  
[EEVBlog thread on decapping](https://www.eevblog.com/forum/projects/decapping-and-chip-documentation-howto/)  
[Experiment: IC-Entkapselung mit Kolophonium (German)](https://archive.ph/kQv45) (link to archive.today)  
[Decapping, Optics, Delayering in German](https://www.richis-lab.de/Howto.htm)  
[IC Reverse Engineering](https://revspace.nl/IC_Reverse_Engineering)  
[Home IC Decapping](https://hackaday.io/project/165521-home-ic-decapping)  
[The Layman's Guide to IC Reverse Engineering](https://siliconzoo.org/tutorial.html)
