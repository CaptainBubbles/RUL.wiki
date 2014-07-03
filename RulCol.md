# RUL.RulCol

RUL offers a variety of functions for generating random colors. Depending on which framework you are using this library with, the names of functions and types of parameters may differ slightly.  
**Keep in mind that Unity colors use the [0-1] (floating point) instead of the more common [0-255] (integer) range for their argb components.**

### Col RandColor()
Returns a completely random, opaque color

### Col RandColor(int alpha)
**alpha** : _Opacity between 0 and 255_  
Returns a completely random color with the specified alpha value

### Col RandColor(int alpha, int lightness)
**alpha** : _Opacity between 0 and 255_  
**lightness** : _Lightness between 0 and 255  
Returns a random color with the specified alpha value and lightness

### Col RandColor(Col baseColor, float maxRelativeVariance)
**baseColor** : _The base for the random color_  
**maxRelativeVariance** : _A value between 0 and 1 specifying the maximum variance from the base color's RGB components_  
Returns a color that looks similar to the specified base color. _maxRelativeVariance_ determines how much the randomized color may differ from the original

### Col RandColor(Hues hue, LuminosityTypes luminosity)
**hue** : _The approximate hue of the random color_  
**luminosity* : _The approximate luminosity of the random color_  
Returns a color with the specified hue and luminosity

### Col RandColor(Hues hue)
**hue** : _The approximate hue of the random color_  
Returns a color with the specified hue and a random luminosity

### Col RandColor(Col colA, Col colB)
**colA** _The first bound for the random color's rgb-components_  
**colB** _The second bound for the random color's rgb-components_  
