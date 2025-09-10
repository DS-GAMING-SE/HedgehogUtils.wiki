# Miscellaneous
## DestroyOnExitForm
This is a component made to destroy VFX if the character it is attached to leaves a given [Form.](https://github.com/DS-GAMING-SE/HedgehogUtils/wiki/Forms) This component only works on prefabs that have a RoR2 EffectComponent. It works by using the EffectComponent's rootObject, which should be the character it is attached to if you use EffectManager.SimpleMuzzleFlash or if you use effectData to parent the object to the character. The VFX that appears when the Super form is about to run out uses this component

## MomentumPassive
Adding this component to a character will give them the Momentum passive, as seen on Sonic. It raises or lowers the character's movement speed stat based on whether they're moving up hill or down hill. For flying characters (Determined using RoR2's ICharacterFlightParameterProvider component), speed is built up by moving in a straight line. The minimum and maximum speed multipliers of the passive are controlled by the maxSpeedMultiplier and minSpeedMultiplier properties of the component. Make a new class based on the MomentumPassive to change these values from the default.

The skill name token and description token for the default Momentum passive are available in the **Language.cs** file.

### MomentumStats
This file has the RecalculateStatsAPI event that applies the stat changes from the momentum passive.

## StayOnGround
This component attempts to keep high movement speed characters from randomly popping up off the ground. It doesn't work that well, but it's better than nothing.
# Helpers
## SuperFormText
Returns the string you give it but recolored bright yellow to match other Super form related descriptions.
## Flying
This is a quick and small method that checks whether a character is flying. Be sure to cache the ICharacterFlightParameterProvider if you're going to be checking it multiple times within an entitystate/component/whatever.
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