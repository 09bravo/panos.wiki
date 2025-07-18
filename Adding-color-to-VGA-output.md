# Overview
printing colored output with VGA (Video Graphics Array) is not as complicated as you probably think!, although we sadly can't use Modern RGB, VGA does support 18 bit RGB, but sadly (again) we can only use 256 in 256 color mode (duh) or only 16 in text mode ... but hey, at least we are not stuck at black and white. The general rule of thumb when if you want to print colored output with VGA in c, that we start with this prefix ```0x``` (which means use hex aka base 16), then we add the color value that we want (which you can see from the table later) for example if I want a black background we can do this ```0x00```, Now lets add some blue text ```0x01```, And congrats it will print a black background with blue text!, what if i want some white text ?, Well you can simple do this ```0x0F``` , Now what if we want brown background with pink as the color of the text ?, so we can do it with this ```0x6C``` (if you are wondering what does ```D``` mean, it equals to the number 14 in base 16, which result in light magenta or pink, base 16 works like this, 1-10 nothing special yet, until you reach 11, ABCDEF, A equals 11, B equals 12, C equals 13, and D equals 14, and F equals 15, so if we want to print bright cyan we will not do ```0x011``` this is wrong, we do this instead ```0x0A```). And congrats now you know how to print colors in VGA!.
# 16 color plate Table
Thanks to Wikipedia, we have a clear list of available colors 
```
0 	0 	Black 	000000 	#000000
1 	1 	Blue 	000001 	#0000AA
2 	2 	Green 	000010 	#00AA00
3 	3 	Cyan 	000011 	#00AAAA
4 	4 	Red 	000100 	#AA0000
5 	5 	Magenta 000101 	#AA00AA
20 	6 	Brown 	010100 	#AA5500
7 	7 	White / light gray 	        000111 	#AAAAAA
56 	8 	Dark gray / bright black 	111000 	#555555
57 	9 	Bright Blue 	111001 	#5555FF
58 	10 	Bright green 	111010 	#55FF55
59 	11 	Bright cyan 	111011 	#55FFFF
60 	12 	Bright red 	111100 	#FF5555
61 	13 	Bright magenta 	111101 	#FF55FF
62 	14 	Bright yellow 	111110 	#FFFF55
63 	15 	Bright white 	111111 	#FFFFFF 
```
# Sources
https://en.wikipedia.org/wiki/VGA_text_mode

https://en.wikipedia.org/wiki/List_of_16-bit_computer_color_palettes

https://wiki.osdev.org/VGA_Hardware

https://en.wikipedia.org/wiki/Enhanced_Graphics_Adapter