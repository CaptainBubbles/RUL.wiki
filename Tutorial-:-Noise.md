#Tutorial 05 - Noise

RUL is able to generate several types of noise, but the most useful one will likely be [Perlin noise](https://en.wikipedia.org/wiki/Perlin_noise) . Two-dimensional perlin noise can be used in order to procedurally generate textures, 2D maps, 3D terrain(via heightmaps) and more.  This tutorial will show you how to generate perlin noise with _RUL.RulNoise_ .  
**As of 1.1.0 Simplex noise is also supported! All the methods that are mentioned in this tutorial are also available for Simplex noise**  

##With default parameters

    float[,] noise = RulNoise.RandPerlinNoise2(600,600); //Perlin noise with the size 600x600

**Output:**

![](https://i.imgur.com/xyl1Zzk.png)  
That's all it takes to get some nice looking Perlin noise for your game or simulation. But what if you want more customization?

##With customized parameters

There are 4 parameters that allow you to customize the appearance of your perlin noise.

###Frequency

The frequency of the noise function.A high frequency will make the noise look more random, while a low frequency will make the noise look more flat and bland.  
The default value for this parameter is **1**  
Here is what our perlin noise from earlier would look like with different frequencies :  
![frequency : 0.3](https://i.imgur.com/x1G2G5P.png)  ![frequency : 1.7](https://i.imgur.com/pprg7kN.png)

###Persistence

The rate at which the frequency decreases for each octave. Increasing this value will make the noise rougher, while decreasing it will make it smoother.  
The default value for this parameter is **0.5**  
Here is what our perlin noise from earlier would look like with different persistences :  
![persistence : 0.2](https://i.imgur.com/56pkvOL.png)  ![persistence : 0.8](https://i.imgur.com/dLCYYz3.png)  

###Octave count

The octave count determines how many noise functions are combined. Increasing this value will make the noise look more fractal, decreasing it will make the noise look more simple and stylized.  
**Increasing this value will significantly increase computation time.**  
The default value for this parameter is **6**, Min : **1**, Max : **32**  
Here is what our perlin noise from earlier would look like with different octave counts :  
![octave count : 2](https://i.imgur.com/SWuaRBK.png)  ![octave count : 15](https://i.imgur.com/YnNej2v.png)  

###Amplitude

The highest value any point in the noise can have.  
The default value for this parameter is **1**

##Uses
You could just use the generated noise as a texture (for say, clouds,rocks, or with some modifications even for wood), but Perlin noise can also be used for 2D and 3D terrain generation, like this : 

![](https://i.imgur.com/j095zjc.png)  
or this :  
![](https://i.imgur.com/dhNlmJB.png)