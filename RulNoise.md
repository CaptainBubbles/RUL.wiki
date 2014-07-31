# RUL.RulNoise

### _float[]_ RandNoise1(int length)
**length** : _The length of the random noise_  
Returns a random, one-dimensional array of floats between 0 and 1

### _float[,]_ RandNoise2(int width, int height)
**width** : _The width of the random noise_  
**height** : _The height of the random noise_  
Returns a random, two-dimensional array of floats between 0 and 1

### _float[,,]_ RandNoise3(int width, int height, int depth)
**width** : _The width of the random noise_  
**height** : _The height of the random noise_  
**depth** : _The depth of the random noise_  
Returns a random, three-dimensional array of floats between 0 and 1

### _float[,]_ RandPerlinNoise2(int width, int height)
**width** : _The width of the perlin noise_  
**height** : _The height of the perlin noise_  
Creates 2-dimensional perlin noise with default parameters

### _float[,]_ RandPerlinNoise2(int width, int height, float frequency, float persistence, int octaveCount, float amplitude)  
**width** : _The width of the perlin noise_  
**height** : _The height of the perlin noise_  
**frequency** : _The noise function's frequency. A high frequency will make the noise look more randomized, while a low frequency will make it appear more flat and bland_  
**persistence** : _The rate at which the frequency decreases for each octave. This value determines the "roughness" of the terrain_  
**octaveCount** : _The amount of octaves that will be combined to create perlin noise. A high octave count makes the noise look more fractal, while a lower count will make it look simpler and more stylized. Increasing this value will significantly increase the required computation time._  
**amplitude** : _The highest possible value for each coordinate_  
Returns 2-dimensional perlin noise with the specified attributes.  

### _float[,]_ RandSimplexNoise2(int width, int height, float frequency, float persistence, int octaveCount, float amplitude)  
**parameters** : _See parameters for perlin noise_  
Returns 2-dimensional Simplex noise with the specified attributes.  

### _float[,,]_ RandSimplexNoise3(int width, int height, int depth, float frequency, float persistence, int octaveCount, float amplitude)  
**parameters** : _See parameters for perlin noise_  
Returns 3-dimensional Simplex noise with the specified attributes.  

Default parameters for frequency, persistence, octaveCount and amplitude : **1,0.5,6,1**  
Note that you can also instantiate _RUL.Generators.SimplexGenerator_ (or the Perlin noise equivalent) in order to obtain individual noise samples.  
**Visit the tutorial for more information and illustrations on Simplex and Perlin noise**