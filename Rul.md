# RUL.Rul

## Random numbers

### _void_ Initialize()  
Initializes the pseudo-random number generator with a random seed. This function is called automatically the first time Rul is used.

### _void_ Initialize(int seed)
**seed** : _A 32 bit integer that will be used as the seed for the underlying pseudo-random number generator_  
Initializes the pseudo-random number generator with the given 32 bit seed.

### _int_ Seed
The read-only seed of the pseudo-random number generator.

### _float_ RandFloat()
Returns a random floating point number between 0 and 1.

### _float_ RandFloat(float max)
**max** : _The exclusive upper limit for the random number_  
Returns a random floating point number between 0 and max.

### _float_ RandFloat(float min, float max)
**min** : _The exclusive lower limit for the random number_
**max** : _The exclusive upper limit for the random number_  
Returns a random floating point number between min and max.

### _double_ RandDouble()
Returns a random double precision floating point number between 0 and 1.

### _double_ RandDouble(double max)
**max** : _The exclusive upper limit for the random number_  
Returns a random double precision floating point number between 0 and max.

### _double_ RandDouble(double min, double max)
**min** : _The exclusive lower limit for the random number_
**max** : _The exclusive upper limit for the random number_  
Returns a random double precision floating point number between min and max.

### _int_ RandInt(int max, InclusionOptions option = InclusionOptions.Lower)
**max** : _The upper limit for the random number. This limit is by default exclusive_  
**option** : _Determines if the limits are exclusive or inclusive_  
Returns a random integer between 0 and max.

### _int_ RandInt(int min, int max, InclusionOptions option = InclusionOptions.Both)
**min** : _The lower limit for the random number_  
**max** : _The upper limit for the random number_  
**option** : _Determines if the limits are exclusive or inclusive_  
Returns a random integer between min and max. Both limits are inclusive by default.

### _long_ RandLong(long max, InclusionOptions option = InclusionOptions.Lower)
**max** : _The upper limit for the random number. This limit is by default exclusive_  
**option** : _Determines if the limits are exclusive or inclusive_  
Returns a random long between 0 and max.

### _long_ RandLong(long min, long max, InclusionOptions option = InclusionOptions.Both)
**min** : _The lower limit for the random number_  
**max** : _The upper limit for the random number_  
**option** : _Determines if the limits are exclusive or inclusive_  
Returns a random long between min and max. Both limits are inclusive by default.

## Misc

### _bool_ RandBool()
Returns true or false

### _int_ RandSign()
Returns 1 or -1

### _void_ Shuffle(T[] elements)
**elements** : _The array that will be shuffled_  
Shuffles the elements of the given array

## Random Selections

### _T_ RandElement(params T[] elements)
**elements** : _An array of objects_  
Returns a random element from the array.

### _T_ RandElement(T[] elements, params float[] probabilities)
**elements** : _An array of objects_  
**probabilities** : _The probability for each element to be selected (between 0 and 1)_  
Returns a random element from the array, respecting the given probability for each element.

### T RandElement(RandObject<T>[] objects)
**objects** : _An array of [RandObjects](https://github.com/CaptainBubbles/RUL/wiki/RandObject)_  
Returns a random element from the array, respecting the given probability for each element.