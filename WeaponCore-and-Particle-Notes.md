# Particles:
1. When VolumetricLight = true
* Shadow alpha multiplier: Billboards with low alpha become even more transparent in the shade when light or volumetric light is enabled. Increasing this number helps make billboards more opaque in shade. A value of 5 seems to work well.
* Ambient light factor: appears to multiply color intensity regardless if in a bright or dim area. Likely affects ambient light number of skybox.
* If either Shadow alpha multiplier or Ambient light factor are set to 0 then sprites will not emit any light.
* When Light or VolumetricLight are true, billboards appear substantially lighter and brighter in the sunlight.
* For billboards that appear to be lit in the dark `Light = false`, `VolumetricLight = false`, `Shadow alpha multiplier = 5`, and `Ambient light factor = 1` give the best effect, although they don't appear to give much bloom.
2. Life appears to be absolute time in seconds.
* Life is also independent of other properties, i.e. Color or ColorIntensity do not scale with Life. If you set life to 0.25, then you will not see any other property effects past 0.25.
3. Explosions and Hit particles do not work with DetonateOnEnd if AreaEffect is anything but Disabled, Explosive, or Radiant
4. Shrapnel AV must have Lines.Tracer.Enable = true, and must have MaxTrajectory greater than 0.
5. Its better to fade out billboards using color intensity 0 rather than alpha zero
* Alpha 0 seems to make billboards appear to shrink in radius, but color intensity fades them out  evenly.
6. Radius must have at least 3 keys to avoid the particle reversing the radius which makes them appear to shrink instead of grow.
7. Rotation Reference: 
* 0 and 3 appear to be relative to the player and rotates around the ammo's axis, and `Angle` has no affect at all. 
* 1 and 2 appear to be relative to the world coords, and `Angle` does work in this mode
* More research is needed, such as the muzzle particle used on the MA Slinger/Tiger weapons.
8. Camera Bias moves the particle toward the viewer the declared number in meters.

# WeaponCore:
* Having an AOE radius set on a anti missile lasers for some reason makes it just pass through the missiles. -pilfit
* Vanilla replacer will only work if the mod name on the workshop starts with "WCVanilla", or local if the path contains "AppData\\Roaming\\SpaceEngineers\\Mods\\VanillaReplacement"