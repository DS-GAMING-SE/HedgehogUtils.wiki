# Miscellaneous
## DestroyOnExitForm
This is a component made to destroy VFX if the character it is attached to leaves a given [Form.](https://github.com/DS-GAMING-SE/HedgehogUtils/wiki/Forms) The VFX that appears when the Super form is about to run out uses this component

This component only works on prefabs that have a RoR2 EffectComponent. It works by using the EffectComponent's rootObject, which should be the character it is attached to if you use EffectManager.SimpleMuzzleFlash or if you use effectData to parent the object to the character.

## MomentumPassive
Adding this component to a character will give them the Momentum passive, as seen on Sonic. It raises or lowers the character's movement speed stat based on whether they're moving up hill or down hill. For flying characters (Determined using RoR2's ICharacterFlightParameterProvider component), speed is built up by moving in a straight line. The minimum and maximum speed multipliers of the passive are controlled by the maxSpeedMultiplier and minSpeedMultiplier properties of the component. Make a new class based on the MomentumPassive to change these values from the default.

The skill name token and description token for the default Momentum passive are available in the **Language.cs** file.

### MomentumStats
This file has the RecalculateStatsAPI event that applies the stat changes from the momentum passive.

## StayOnGround
This component attempts to keep high movement speed characters from randomly popping up off the ground. It doesn't work that well, but it's better than nothing.

## ChaosSnapManager
This object is used for handling the Shadow/Chaos style teleporting effect. You can see this effect in game by using Drifter's Repossess to throw a Chaos Emerald at an enemy. This is an object that is instantiated at the beginning of every stage. Here are ways you can use this object to teleport someone
```cs
// This is the default teleport method. 
// This will automatically determine the speed of the teleporting animation based on the HullClassification of the target
HedgehogUtils.Miscellaneous.ChaosSnapManager.instance.Teleport(target, teleportFootPosition);

// Here is a similar method but it gives you control over the speed of the animation
HedgehogUtils.Miscellaneous.ChaosSnapManager.instance.Teleport(target, teleportFootPosition, startDuration, endDuration);

// This is what the Chaos Emeralds thrown by Drifter use to teleport targets
// In Drifter's case, the minDistance is 30f and the maxDistance is 50f
HedgehogUtils.Miscellaneous.ChaosSnapManager.instance.TeleportBodyToRandomNode(target, minDistance, maxDistance);
```
You can also create the teleport VFX on its own using the static **TeleportVFX** method. This will create the networked particle effect as well as apply the TemporaryOverlay (glowing effect on the body itself). The scaling of the duration of the particle and the TemporaryOverlay are both handled by the **ChaosSnapVFX** component put on the vfx particle object.

## Death
This is the entity state used for the death state of characters like Sonic. Like all death states, this should be set to the **deathState** in your character's **CharacterDeathBehaviour**. 

It plays the **Death** animation state found in the **FullBody, Override** layer. The state automatically reads the duration of the death animation and uses that as the duration of the stage. As the animation is about to end, the character model will dither/fade out. The character model will be destroyed once the animation ends. 

**You can use the state as is on whatever character you want**. Making a subclass of it should only be necessary if you want to change things such as the animation layer or how long the model fading away lasts.

# Helpers
## SuperFormText
Returns the string you give it but recolored bright yellow to match other Super form related descriptions.
## wipIcon
Returns the rich text string for the yellow wrench icon that old versions of RoR2 used to show that something is a work in progress
## Flying
This is a quick and small method that checks whether a character is flying. Be sure to cache the ICharacterFlightParameterProvider if you're going to be checking it multiple times within an entitystate/component/whatever. I only realized until way after making this that the CharacterMotor has an isFlying bool, making this method useless outside of ultra-niche scenarios
## EndChrysalis
If Milky Chrysalis ends while you're in the air, you'll very slowly fall until you touch the ground. This effect prevents your Y velocity from going below a certain number, which is quite annoying for using skills where you want to move downwards, such as Sonic's homing attack. This method ends that slow falling state immediately.
## CopySkillDef
Creates and returns a new SkillDef that has the same values as the input one. This does not include any values specific to a subclass of SkillDef.
### CopyBoostSkillDef
Creates and returns a new SkillDef that has the same values as the input one, including ones from **IBoostSkill**. This method lets you convert between **BoostSkillDef** and **RequiresFormBoostSkillDef**.
# Language
The Language.cs file has a few language tokens that can be referenced
### launchKeyword
Add this to your SkillDef's keyword token list to have the description about Launching appear when hovering over your skill.
### momentumPassiveNameToken & momentumPassiveDescriptionToken
The name and description for the Momentum passive, in case you want to give the passive to your own survivor. If your survivor uses a version of the Momentum passive with different stats from the default, the description from this token won't be accurate.