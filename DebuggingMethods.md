## Debugging Methods
---

If your Shader is experiencing Issues,<br>
there are several "Tools" LUX provides which might help you determine the Problem.<br>

---

### lux_debug_dynamicstate

Requires DLL's to be compiled in Debug. ( At the Moment )<br>
<br>
When the Material Name is fed to this ConCommand it will collect,<br>
then spew what the C++ Portion of your Shader is trying to do.<br>
Some Warnings may be printed depending on the Amount of Information collected from this.<br>
<br>
This is an Alternative to Framecapturing Software,<br>
but brings a Limitation with it, that you SHOULD be aware of.<br>
In Source when setting Constant Registers via the ShaderAPI, their Values do not reset.<br>
If you write float4(1.0f, 0.0f, 0.0f, 1.0f) to c0 the next Shader will have the exact same c0.<br>
UNLESS you write a *new* Value to c0.<br>
<br>
*Meaning* if you are checking for whether your Registers are set correctly, make sure all the Registers you need are set too.<br>
<br>
NOTE: Might not work correctly with projected Texture Passes.<br>

![LUX](Images/DebugDynamicState.png)

---

### lux_vcshotreloads_toggle

LUX allows for .vcs Files to be "reloaded".<br>
Frankly the Name kinda doesn't make any Sense, what actually happens is that a copy gets made under a different Name and when you close the Game those Files get cleaned up.<br>
Anyways I digress.<br>
After using the ConCommand the System will reload Materials,<br>
caching which .vcs File is used by what Material.<br>
You can read out the List created for each .vcs File using lux_vcshotreloads_read.<br>
<br>
Once .vcs reloads are toggled, ShaderCompile Script will try to find the Games Process and run it with -hijack +lux_vcshotreloads_pulse.<br>
You can also manually invoke the pulse using lux_vcshotreloads_pulse yourself.<br>
<br>
This can make development significantly faster by brute-forcing Results.<br>
Just return the Variables you suspect are messed up and recompile the Shaders.<br>
This is pretty much another Alternative for Framecapture Software, with it's own Limitations.<br>
<br>
NOTE: If your Shader fails compiling or you changed the Amount or Order of Combos, the reload will break the Shader in-Game.<br>
In case of the later you can apply the new include Directives by hot-reloading from Visual Studio.<br>
<br>
NOTE2: The Process Names searched for can be found in ``ShadersBuildDirectories.bat``

---

### lux_debug_breakpoint

When a Debugger is attached, you can run this with the Material Name and the ShaderState you want to debug.<br>
Running it with "Shadow" or "Dynamic" as your second Argument will cause the Debugger to hit a Breakpoint in the Draw Function of CBaseShader.<br>
Usually CBaseShader is used by every Shader so setting a Breakpoint there doesn't make much sense, but by reloading the Materials we can ensure you are on the correct Material.<br>
<br>
Once VS stopped in CBaseShader:: you can step through slowly or use actual breakpoints in your Shaders C++ Code.<br>
From which you can then verify if your C++ Code is working correctly.<br>

![LUX](Images/DebugBreakPoint.png)

---

### Other

Other than this you have to debug the same way you would have done before.<br>
Framecapture Software, applying Logic or simply bruteforcing.<br>