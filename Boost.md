# Entity States
The HedgehogUtils.Boost.EntityStates namespace contains the base for the entity states needed for the boost skill. You will need to make your own entity states built off of each one.
## BoostEnter
This entity state should be the activation state of the skill. The BoostEnter state itself never should last for more than a frame. Its only purpose is to decide which of the other Boost entity states you should start as when you first use the skill.
## Boost
This is the entity state primarily used for the Boost skill. ---.
## BoostIdle
This is the entity state used for when you're standing still while boosting. An important thing to note about this skill is the EnterBoost method, which should set your next state to a type matching your skill's Boost entity state.
## Brake
---.
# Boost Logic
This component is what controls the boost meter. This component is necessary for any character with a Boost skill. This component does not handle displaying the boost meter's UI on screen.
# Boost Meter
--- ima be real i'm not sure how to handle boost meter for hedgehogutils. not decided if I will just take the one from Sonic and make it part of this mod
# Assets
The VFX for boosting can be generated in code using methods provided in HedgehogUtils.Assets. All you need to do to create the new VFX prefabs is to put in values for size, alpha, color, etc.
## CreateNewBoostFlash
This is used for the VFX that plays for a brief moment when you activate the Boost. Here are some of the values used in Sonic's boost VFX for reference
* **Power Boost Size:** 1
* **Power Boost Alpha:** 1.3
* **Super Boost Size:** 1.3
* **Super Boost Alpha:** 1.6
## CreateNewBoostFlash
This is used for the VFX that constantly exists around you while Boosting. Here are some of the values used in Sonic's boost VFX for reference
* **Power Boost Size:** 1
* **Power Boost Alpha:** 0.65
* **Super Boost Size:** 1.3
* **Super Boost Alpha:** 0.8