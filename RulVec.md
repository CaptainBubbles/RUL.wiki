# RUL.RulVec

## 2D

### Vec2 RandVec2(float lowerBoundX, float lowerBoundY, float upperBoundX, float upperBoundY)
**lowerBoundX** : _Lower limit for the x-component_  
**lowerBoundY** : _Lower limit for the y-component_  
**upperBoundX** : _Upper limit for the x-component_  
**upperBoundY** : _Upper limit for the y-component_  
Returns a random 2-dimensional vector within the specified range

### Vec2 RandVec2(Vec2 baseVector, float maxXVariance, float maxYVariance)
**baseVector** : _The vector that will be used as a base for the new random one_  
**maxXVariance** : _The highest possible difference between the vectors' x-components_  
**maxYVariance** : _The highest possible difference between the vectors' y-components_  
Returns a 2-dimensional vector whose components can vary from the base vector by a limited amount.

### Vec2 RandVec2(Vec2 baseVector, float maxAngle)
**baseVector** : _The vector that will be used as a base for the new random one_  
**maxAngle** : _The greatest possible angle(in radians) between the base vector and the rotated random vector_  
Returns a randomly rotated version of the given base vector

### Vec2 RandUnitVec2()
Returns a random 2-dimensional vector with the length 1

### Vec2 RandVecInCircle(float circleRadius)
**circleRadius** : _The radius of the circle containing the random vector_  
Returns a random 2-dimensional vector that lies in the circle with the specified radius

### Vec2 RandDirection2()
Returns a 2-dimensional vector that points up, down, left or right
