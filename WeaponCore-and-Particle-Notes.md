# Particles:
1. When VolumetricLight = true
* Shadow alpha multiplier: appears to change the sprite's color alpha depending on if in the shade or not. Uncertain if larger number increases or decreases alpha. Leave at 1 for most situations
* Ambient light factor: appears to multiply color intensity regardless if in a bright or dim area. Likely affects ambient light number of skybox.
* If either Shadow alpha multiplier or Ambient light factor are set to 0 then sprites will not emit any light.
2. Life appears to be absolute time in seconds.
3. Explosions and Hit particles do not work with DetonateOnEnd if AreaEffect is anything but Disabled, Explosive, or Radiant
4. Shrapnel AV must have Lines.Tracer.Enable = true, and must have MaxTrajectory greater than 0.
5. Its better to fade out billboards using color intensity 0 rather than alpha zero
* Alpha 0 seems to make billboards appear to shrink in radius, but color intensity fades them out  evenly.

# WeaponCore:
* Having an AOE radius set on a anti missile lasers for some reason makes it just pass through the missiles. -pilfit