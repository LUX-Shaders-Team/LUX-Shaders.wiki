# Working from this repository : 
### Downloading the repository

I suggest setting up a GitHub Account and cloning the repository.
Personally, I use GitHub Desktop because its a GUI, its free _and_ its easy to use!
This will allow you to track changes you have made and revert them when something goes wrong.
It will also make it easier to share your progress with others.
GitHub allows you to make a fork of this repository, so that you can upload your changes as well.

# Copying into an existing repository : 
### **Disclaimer** : 
The Shaders from this repository require the Shader Constant Register Hack. Which has to be applied to the Client Code (Client.dll)
Without this change the game will just crash!
I will add more information about it here later

## Integrating Shaders : 
### SDK2013SP :
If you don't have any custom Shaders yet ( this doesn't include Mapbase custom Shaders )
Entirely nuke your local version of the materialsystem/stdshaders/ Folder. Then, copy the stdshaders/ folder from this repositories sp/src/materialsystem/ folder.
If you are on Mapbase : These Shaders can do everything Mapbase Shaders can do **and more**. I defined fallback Shadernames for SDK_ Shaders, making it an easy replacement.
* **This is made to be a total replacement of Mapbase Shaders!**

### SDK2013MP :
If you don't have any custom Shaders yet
Entirely nuke your local version of the materialsystem/stdshaders/ Folder.
Then, copy the stdshaders/ folder from this repositories sp/src/materialsystem/ folder.
LUX Shaders are made with SDK2013MP in mind, there shouldn't be any conflicts and mp features are supported.

### Alien Swarm :
Not supported. Sorry! I considered it at some point but there is just too many ASW specific changes which, if made to still be compatible with the sdk, would drag compile times down.

### The "I'm not a Programmer" version :
Head to --Insert later-- and copy the game_shader_dx9.dll to your mods bin/ folder.
If you are on mapbase you might already have a .dll here, just replace it.
Then copy the shaders/fxc/ folder and put it at the same location inside  your mods repository.
This handles installation of the Shaders themselves, but you still require the Constant Register Hack. --Insert link here later--

### Disclaimer:
The Shaders come pre-compiled with all dependencies!!! ~~except the Shader Constant Register Hack. You have to implement that one yourself~~
Do **NOT** compile the Shaders again, **UNLESS** you made changes to them, or plan on changing them!
If you do that, without having changed anything, **you are wasting your time**, _you are wasting energy_ **and** most importantly once you run into issues, you will be wasting my or someone else's time too! So don't do it, thanks!
This might sound rather condescending, however it has happened a lot that people try to recompile the Shaders for absolutely no reason, no modifications done to them or anything.. Entirely pointless really, if you don't need them recompiled, don't recompile them!
If this is NOT the case, follow the next step :+1: 

## Making changes and compiling them :
### Perl
First thing you need to do, setup Perl.
We use Perl for our Include files.
If you haven't read **Important things about compiling these Shaders** Maybe you should, I mentioned this!
So yes, because we use Perl, you need Perl too! Congratulations!!!

Use [Strawberry Perl](https://strawberryperl.com/), its relatively easy to set up.
Once you have it set up you never need to worry about it ever again, and we all are glad thats the case really.
1. Download,
2. Install.
3. Open a cmd ( Commandline Window : preferably with Admin Privileges )
4. Type `cpan` and hit your Enter key to confirm the commmand. 
5. Type `cpan install String::CRC32` and hit your Enter key to confirm the command.
That should be it for Perl

### SCell555's Shader Compiler
We are using [Scell's Compiler](https://github.com/SCell555/ShaderCompile), which supposedly doesn't have any other hard to install requirements.
However you should be aware, we do not use its Include files, there are various issues why I and some others think they aren't worth it.
You will have to install the ShaderCompiler, **but DO NOT copy/use its `cshader.h` file!!!**
The cshader.h is what forces you to use the new include files, this would break all perl generated include files..

### vsvars32.bat and nMake
There might be an error message in the compile log, something about vsvars32.bat being missing
As for nMake, uh I will update this paragraph later when I know more, but usually the same fix applies
This is something that comes with Visual Studio 2013 and Visual Studio 2015. vsvars32.bat no longer comes with newer versions of Visual Studio apparently
If you have either of them installed, follow these steps to get rid of the message, otherwise just ignore the message.
From our understanding, vsvars32.bat is not technically required to compile the Shaders.
1. Open up the `advanced system settings`. If you are not on win8+ you can simply search this in the Startmenu and find it.
If you are on winduh 10 and have Cortana... Idk good luck with your suffering!
2. Click `Environment Variables` ( somewhere at the bottom ) 
In there somewhere is a `System Variables`, including it should be a `path` Variable. This might be entirely incorrect for win10. Good luck really.
3. Add `full path to Visual studio\VC\bin\amd64` to the `path` Variable.
Example : `C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\bin\amd64`
Wasn't so hard, was it?
TODO: Why the amd64 one and not some other one? Also why is this no longer included with newer Visual Studio versions?
What as the purpose of vsVars32.bat to BEGIN with

Simply run `$Compile_All.bat` and it will build any Shader listed in `$Compile_All_30.txt` that has any change to it!
If you are working on a specific Shader use one of the many other bat files I prepared so you don't have to recompile the entire universe