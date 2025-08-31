# Entity States
The HedgehogUtils.Boost.EntityStates namespace contains the base for the entity states needed for the boost skill. Most of the skill is handled by the Boost entity state, so if you're making your own version of the skill, you will definitely need to make a new entity state based on that.
### Boost
This is the entity state primarily used for the Boost skill. Any **running around or air-boosting** is part of this skill. Air-boosting is determined by the BoostSkillDef before the entity state starts. This state requires a buff to override the buff property. This buff will be what actually increases your movement speed.
### BoostIdle
This is the entity state used for when you're **standing still** while holding the boost skill.
### Brake
This is the entity state for when you **quickly stop moving** while holding the boost skill or **when you turn around too fast while boosting**. This state is usually activated by not having any movement input but still holding the boost skill. 

Generally, when you trigger the Brake state by turning in a 180 too fast, you actually enter the Brake state twice. Once from the moment you let go of the forward direction, you're not inputting any movement. The turning around animation is from the Brake state starting a second time when you input in the opposite direction while braking.

# SkillDef
The Boost skill has multiple entity states, Boost, BoostIdle, and Brake, which you start as and switch between as you use the move. The custom SkillDefs, BoostSkillDef or RequiresFormBoostSkillDef, determine whether to start in the Boost state or the BoostIdle state when you use the move. It is also used as the reference to what your other Boost related entity states you should use. The Boost state is the default activation state of the SkillDef. The BoostIdle and Brake entity states are properties on the SkillDef. The BoostSkillDef also is what decides whether you are air-boosting when you enter the Boost entity state
### activationState
Should be a variant of the Boost EntityState. Do **NOT** use the Boost EntityState directly from HedgehogUtils as part of your skill. Make a subclass of it and change the buff property at least.
### boostIdleState
Should be a variant of the BoostIdle EntityState. Can be the BoostIdle EntityState directly from HedgehogUtils
### brakeState
Should be a variant of the Brake EntityState. Can be the BoostIdle EntityState directly from HedgehogUtils
### boostHUDColor
The color of the filled in boost meter HUD.
# Boost Logic
This component is what controls how much boost meter you have and what values the boost meter HUD should display. This component is necessary for any character with a Boost skill. The amount of boost you have is handled by the server. The client tries to predict what the boost is at so the meter will look like it updates smoothly, but will update to correctly match the server's value OnDeserialize.
### Changing how much boost meter you have
For most use cases, BoostLogic's **InstantChangeBoostMeter** is the best method to use for changing the amount of boost meter you have. It's best to run it on both client and server, but just running it on server is okay too. When run on the server, it just runs either **AddBoost** or **RemoveBoost** based on whether the value is positive or negative. When run on the client, it changes the predicted boost meter amount. You can also call AddBoost or RemoveBoost directly if you want. Those two methods are only meant to be used on the server
### Boost Stat Calculation
The movement speed increase of the Boost is calculated in a very specific way. Part of the movement speed buff is given as an increase to your base movement speed instead of being a normal multiplicative increase. This way, the boost's speed increase will multiply on top of other movement buffs instead of adding on top of them. This makes the boost's speed increase stronger and more significant when you have lots of other movement items. 

The **BoostStats method in BoostLogic** increases your movement speed in this way so it should be used in your **RecalculateStats event** to give the speed increase if you have your boost buff

### alwaysMaxBoost
alwaysMaxBoost is a bool that, if true, will keep the boost meter filled to the max and make it display the infinity symbol. Sonic uses this to have infinite boost while his Super form is active. This is **not** the same as what happens if you get enough cooldown reduction to make your boost infinite. That is done directly in the Boost HUD by comparing your BoostLogic's boostRegen and boostMeterDrain.
# Boost Meter
The boost meter is always part of the HUD, though it is only visible if you are viewing a character that has the **BoostLogic** component. Everything you need for the boost meter should be handled automatically by BoostLogic and the color value defined in your SkillDef. 

Functionally speaking, the meter is made of two parts. One is the actual meter that the player can see, which is under the HUD's CrosshairCanvas. The other part is the component that controls the meter, which is on the main HUD object.

If you want to add something extra to the boost meter, you'll need to make your own HUD element. For example, Sonic's power boost particle effects are set up a very similar way to the boost meter, being made up of a visible particle system and a component on the HUD object that controls the particles. Sonic's power boost particle system parents itself to the boost meter so that both will be in the same place, but they are effectively two separate HUD elements.
# Assets
The VFX for boosting can be generated in code using methods provided in HedgehogUtils.Assets. All you need to do to create the new VFX prefabs is to put in values for size, alpha, color, etc.
## CreateNewBoostFlash
This is used for the VFX that plays for a brief moment when you activate the Boost. Here are some of the values used in Sonic's boost VFX for reference
* **Power Boost Size:** 1
* **Power Boost Alpha:** 1.3
* **Super Boost Size:** 1.3
* **Super Boost Alpha:** 1.6
## CreateNewBoostAura
This is used for the VFX that constantly exists around you while Boosting. Here are some of the values used in Sonic's boost VFX for reference
* **Power Boost Size:** 1
* **Power Boost Alpha:** 0.65
* **Super Boost Size:** 1.3
* **Super Boost Alpha:** 0.8