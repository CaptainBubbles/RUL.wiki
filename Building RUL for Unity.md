#Building RUL for Unity

You may need to compile RUL yourself if you want to use it with a different version of Unity. All you need to do is switch the UnityEngine.dll reference with the dll you would like to target.

**1**.  Open the RUL solution in Visual Studio or MonoDevelop.  
**2**.  Remove the **UnityEngine** reference from the _References_ folder.  
**3**.  Add the version of UnityEngine.dll you would like to target to the references (_Add Reference_ -> Browse)

The path of the Unity dll depends on your OS and your Unity installation path :  
Windows (with default installation path) :  
 **C:\Program Files\Unity\Data\Managed\UnityEngine.dll**  
Mac (with default installation path) : **/Applications/Unity/Unity.app/Contents/Frameworks/Managed/UnityEngine.dll**

**4**  Build RUL (in VS : _Build->Build Solution_ / F7) with Release configuration.  
The new RUL dll should now be ready in _/bin/Release_
