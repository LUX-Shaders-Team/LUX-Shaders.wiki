# Working from this repository : 
### Downloading the repository

I suggest setting up a GitHub Account and cloning the repository.
Personally, I use GitHub Desktop because its a GUI, its free _and_ its easy to use!
This will allow you to track changes you have made and revert them when something goes wrong.
It will also make it easier to share your progress with others.
GitHub allows you to make a fork of this repository, so that you can upload your changes as well.

# Copying into an existing repository : 
### **Disclaimer** : 
The Shaders from this repository require several changes to the client code and/or compiler code ( Vbsp, Vrad ).
Without these changes some features may be unusable, and in fact the game might even crash!
Changes like these include but are not limited to : 
* Shader Constant Registers Hack ( this allows for more than 0-31 constant registers being used on sm3.0 Shaders )
     Not having this will make your game crash whenever any code attempts to set a register >31
* Various debug-view parameters ( that I have yet to implement )
* Limited Lightmap UV support.-requires both Vrad code _and_ .fgd changes! Even then, requires a program that can pack up the UV's
## Integrating Shaders : 
Entirely nuke your materialsystem/stdshaders/ folder and bring over everything from this repositories stdshaders/ folder.
If you are on Mapbase : These Shaders can do everything Mapbase Shaders can do **and more**. I defined fallback Shadernames for SDK_ Shaders so this should cause no conflicts once replaced.
* **This is made to be a total replacement of Mapbase Shaders!**
### If you just want LUX_ Shaders :
Compile the Game_Shader_DX9.dll, by compiling the solution file of your repository that includes the 'Shaders' Project and you are done!
If you are unsure how to do this...
Maybe you shouldn't start with Shaders! Maybe Start with [THIS](https://developer.valvesoftware.com/wiki/Source_SDK_2013) first...
The Shaders come pre-compiled with all dependencies!!!
Do **NOT** compile the Shaders again, **UNLESS** you made changes to them, or plan on changing them!
If you do that, without having changed anything, **you are wasting your time**, _you are wasting energy_ **and** most importantly once you run into issues, you will be wasting my or someone else's time too! So don't do it, thanks!
If this is NOT the case, follow the next step :+1: 

### Making changes and compiling them :
First thing you need to do, setup Perl.
We use Perl for our Include files.
If you haven't read **Important things about compiling these Shaders** Maybe you should, I mentioned this!
So yes, because we use Perl, you need Perl too! Congratulations!!!

Use [Strawberry Perl](https://strawberryperl.com/), its easiest to set up imo.
1. Download,
2. Install.
3. Open a cmd ( Commandline Window : preferably with Admin Privileges )
4. Type `cpan` and hit your Enter key to confirm the commmand. 
5. Type `cpan install String::CRC32` and hit your Enter key to confirm the command.
6. Open up the `advanced system settings`. If you are not on win8+ you can simply search this in the Startmenu and find it.
If you are on winduh 10 and have Cortana... Idk good luck with your suffering!
7. Click `Environment Variables` ( somewhere at the bottom ) 
In there somewhere is a `System Variables`, including it should be a `path` Variable. This might be entirely incorrect for win10. Good luck really.
8. Add `full path to Visual studio\VC\bin\amd64` to the `path` Variable.
Example : `C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\bin\amd64`
Confirm and you are done installing Perl and can now build include files!
Wasn't so hard, was it?

We are using [Scell's Compiler](https://github.com/SCell555/ShaderCompile) which supposedly doesn't have any other requirements.
However as you should be aware from this page, we do not use its Include files!

Simply run `ACROHS_CompileShaders.bat` and it will build any Shader listed in `ACROHS_Compile_30.txt` that has any change to it!