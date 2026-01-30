## Common Issues
---
### The Game crashes a lot

#### Missing Constant Register Hack

The only Reason for MAJOR Instability we have seen is the lack of,<br>
or an incorrect Constant Register Hack.<br>
<br>
This is mentioned in the main Readme of the Project so go read that.<br>
Make sure you have the correct one for whichever Branch you are on.<br>
<br>
Note that the TF2SDK one does not detect Signatures.<br>
After the underlying Issue has been fixed on the TF2SDK, the Hack is no longer required.<br>

---
### My Cables are exploding

This usually happens when Mods using LUX haven't configured ``lux_common_defines.h``.<br>
So whatever SPLINEROPES is set to is opposite of what you need.<br>
<br>
Mods with SplineRopes must use the SplineRope Shader.<br>
Vice Versa Mods that don't use SplineRopes must not use the Shader.<br>
( This is usually when you haven't done anything to Implement them and aren't using Mapbase )<br>
<br> 
By Default LUX is configured to use SplineRopes In-Game.<br>
This was a Consequence of Development, almost everyone that tried LUX needed them, with very few Exceptions.<br>
<br>
If your Cables are exploding on both, make a GitHub Issue because that isn't normal.<br>

---
### Water flickering

#### $HeightFogFactorType Missmatch

If your Water appears to "flicker" usually Position or Angle dependent,<br>
It is probably caused by two Water Materials on your Map,<br>
with conflicting $HeightFogFactorType's.<br>
<br>
Materials with $LightmapWaterFog or $FlowMap will dynamically 'ask' other Materials to render with the Alien Swarm $HeightFogFactorType.<br>
Those without these Parameters will by default ask for the SDK $HeightFogFactorType.<br>
So basically there is two Materials on your Map and they aren't using the same Features.<br>
This is fine as long as both aren't rendered at the same Time or near the same Time.<br>
<br>
We first noticed this Issue on ctf_2fort in TF2C because the Skybox Material asks for the SDK FogFactor, but the Material in the actual Map wants the Alien Swarm one because of $LightmapWaterFog.<br>
<br>
Check out your Materials and then set $HeightFogFactorType to the appropriate Value.<br>
Note that this will make the Material look different and you should account for that.<br>
<br>
If you are REALLY unsure which one you need,<br>
set lux_water_forcefogtype to 1 and 2.<br>
Whichever one looks correct to you, is the Value you want for the Water Materials in your Map.<br>
<br>

#### No Patch VMTs

If the Cubemaps of the Water Material are visibly changing, this means you are using cheap Water Reflection.<br>
Make sure this isn't just a Graphics Options Thing first.<br>
Expensive Reflections might just be disabled because 'Water Detail' is set to the lowest Value.<br>
<br>
The actual Fix for this Issue however is to apply Patch VMT's to these Water Materials.<br>
Meaning selecting the Water Surface in the "Brush Faces" Option of a Cubemap Entity.<br>
This will force the Surface to stay locked to a specific Cubemap, solving the "flickering" Issue.<BR>

#### Flowmapped Water Flickering

Make a GitHub Issue or get in Contact.<br>
This hasn't been observed in testing.<br>

---

### No Shadows from projected Textures

If you are using an AMD Card, run the Game with ``-force_vendor_id 0x10ed``.<br>
This is an Issue with the SDK, not LUX.<br>
It assigns an ATI Vendor ID to AMD Cards, as a Result PCF Shadows don't work.<br>
<br>
If you are working on a TF2SDK Mod.<br>
Simply Force the Vendor ID in your Launcher, there are so far no Issues reported from doing this.<br>

---

### Wireframe Everywhere

Make sure the Game is running at DXLevel 95.<br>
You can force this by starting the game with -dxlevel 95.<br>
If you are on an intel Graphics Card, you should also force ``-force_vendor_id 0x10ed``.<br>
Especially on SDK2013SP it can happen that the Engine thinks you don't support SM3.0 when you actually do.<br>

---

### Graphics Card too dated to support SM3.0

There is nothing we can do to support fossilized Hardware.<br>
The lowest-End Hardware ever tested for LUX was a Laptop with an Intel Integrated GPU.<br>
I'm sure you can at least level up to that.<br>

---