# Presentation
OpenWheel is a project meant to generate wheels, tyres and tracks that can be 3D printed, as well as gearing used to transmit power to the wheels, or anything else. 
The gearings are not the main goal of this project, but they are provided along and can be used in whatever way.
The general objective of this project is to provide highly configurable 3D printable wheels, and the assorted tyres or tank tracks for 3D printing in soft materials such as ninjaflex.

Everything is meant for easy 3D printing, without supports, post processing of whatever. You either use the provided STL models, or generate your own, 3D print, and install it :)

Also, size is not constrained, you can do whatever size you are able to print, and adjust/tweak everything about your wheels by changing a few variables.

# Use of Openscad
The code source is made to use with OpenScad, an opensource parametric CAD software available on all major platforms.
OpenScad relies on code to generate the intended objects, unlike softs like sketchup that requires the user to click here and there, and know the interface to use it.

With openscad, you don't need to know the software much. There is a language, but you don't need to know it either to use openwheels. The technical part has been taken care of by this project. Indeed, in order to change things and design your very own set of wheels, you only need to open the example files, and modify the corresponding variables according to your needs.
Then by hitting F5, a render is generated, and you can visualize your wheel. When satisfied, hit F6, and it will do a complete render. Once done, you can click File, then Export, then Export as stl, and save a STL file that can be opened with any major 3D printing software/slicer (cura, slicer, etc), and ready for 3D printing.

# Parametric conception
This project uses parametric conception. It means that everything that can be changed is defined within variable. If you change the value of the said variable, everything that depends on it will automatically be re-calculated.
Below are 2 images depicting this. In this example, the only difference is that on the first picture, the number of arms was set to 3 ,
![Wheel with 3 arms](https://cdn.hackaday.io/images/8199351475944253449.png)
in this second picture, the number of arms was set to 16 : 
![16 arms](https://cdn.hackaday.io/images/3725291475944281859.png)

Every aspect of the wheels/tracks is designed that way, and can be changed by changing the value of a variable.

# Easy 3D printing
Whether you use the provided STL or generate your own, all parts are oriented the right way for 3D printing, and are meant for 3D printing in mind. It means that there are no bridges, complex overhangs, or any need for support.
It is meant to 3D print the part, pop it of the print surface, and install it right away.
Depending on the quality of your printer and/or your settings, you may need some light cleaning, but not that much if any at all. Most holes are also made for easy fit (some are tighter for a strong fixation).


