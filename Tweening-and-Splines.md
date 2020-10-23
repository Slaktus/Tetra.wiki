Lightweight, bare-bones [easing and tweening library](https://github.com/Slaktus/Tetra/tree/master/Tetra/Tweening) that depends on [Unity's SIMD-optimized mathematics library](https://github.com/Unity-Technologies/Unity.Mathematics). Features a a static `Easing` class with public interfaces for easing and a set of tween classes for:

+ ints
+ floats
+ float2s
+ float3s
+ float4s
+ quaternions
+ splines

While the abstract `Tween` base class is not generic, a generic instance is necessary to update and retrieve values. The tweening classes are extremely simple, and the goal is speed, simplicity, flexibility and reusability. 

*__Usage:__*
```C#
//Construct a tween with full set of arguments
FloatTween floatTween = new floatTween(
    from: 0,
    to: 3,
    duration: 1.5f,
    ease: Ease.Type.ExpoInOut,
    start: true,
    delay: 1);

//Construct a tween with no arguments
Float4Tween float4Tween = new Float4Tween();
float4Tween.SetFromTo(new float4(0,0,0,0), new float4(1,1,1,1), forceUpdate: false);
float4Tween.SetEase(Easing.Type.BackInOut);
float4Tween.Setduration(1.8f);
float4Tween.SetDelay(0.2f);
float4Tween.Start();

//Tweens can be ticked by delta, or by time
float4 nextValue = float4Tween.Update(delta);
float4 arbitraryValue = float4Tween.SetElapsedTime(1.2f);

//If a delay is set, the tween will be running and its elapsed time will increase
//but its value will not be changed until the elapsed time exceeds the delay.
float4Tween.Update();
float4 valueA = float4Tween.Update(delta);
float4 valueB = float4Tween.Update(delta);

bool4 comparison = valueA == valueB;

if (comparison.x && comparison.y && comparison.z && comparison.w)
    Debug.Log("valueA and valueB are equal!");

while (float4Tween.delayed)
    float4Tween.Update(delta);

valueA = float4Tween.Update(delta);
valueB = float4Tween.Update(delta);

bool4 comparison = valueA == valueB;

if (!comparison.x || !comparison.y || !comparison.z || !comparison.w)
    Debug.Log("valueA and valueB are *NOT* equal!");

//Pausing a tween prevents its update from incrementing the elapsed time or 
//changing the value
float4Tween.Pause();
valueA = float4Tween.Update(delta);
valueB = float4Tween.Update(delta);

comparison = valueA == valueB;

if (comparison.x && comparison.y && comparison.z && comparison.w)
    Debug.Log("valueA and valueB are equal!");

//Restarting a tween initializes its value
float4Tween.Restart();
float4 fromValue = float4Tween.value;

//Completing a tween sets its value to the target
float4Tween.Complete();
float4 toValue = float4Tween.value;

//Restarting a tween also resets its delay
float4Tween.Restart();

valueA = float4Tween.Update(delta);
valueB = float4Tween.Update(delta);

comparison = valueA == valueB;

if (comparison.x && comparison.y && comparison.z && comparison.w)
    Debug.Log("valueA and valueB are equal!");

```

Once a tween is instanced, all of its variables can be changed without allocations, except for spline tweens which require allocations to rebuild the look-ups for constant speed approximation.

Splines assume float3 input and output and requires instances, so there are no stand-alone solvers that can operate on a set of points. Spline instances can be be used by themselves or wrapped in a tween, and only require allocations when instantiated or rebuilt.

[Splines](https://github.com/Slaktus/Tetra/tree/master/Tetra/Splines) and spline tweens support:

+ [Cubic beziers](https://github.com/Slaktus/Tetra/blob/master/Tetra/Splines/CubicBezierSplineSolver.cs)
+ [Quadratic beziers](https://github.com/Slaktus/Tetra/blob/master/Tetra/Splines/QuadraticBezierSplineSolver.cs)
+ [Catmull-Rom splines](https://github.com/Slaktus/Tetra/blob/master/Tetra/Splines/CatmullRomSplineSolver.cs)
+ [Straight lines](https://github.com/Slaktus/Tetra/blob/master/Tetra/Splines/StraightLineSplineSolver.cs)

*__Usage:__*
TODO

[Back to table of contents](https://github.com/Slaktus/Tetra/wiki)