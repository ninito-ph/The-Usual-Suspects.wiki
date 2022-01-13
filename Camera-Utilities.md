### Description
This class is a growing collection of useful Camera-related utility functions.

### Usage
Utilize the `CameraUtilities` class. The class is static, as are all its methods.

#### MainCamera
Main Camera is a property that returns Camera.main, but caches the result. It checks itself for null before returning a value, so it will never return null, unless your scene lacks a main camera.
```cs
Camera main = CameraUtilities.MainCamera; // Will only call Camera.main the first time it is accessed
```