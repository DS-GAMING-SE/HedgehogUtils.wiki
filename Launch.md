# Launch
Launch is the ability to temporarily turn targets into projectiles. Launched targets will be stunned and sent in a straight line damaging any enemies they run into. This will last for a variable amount of time or until they hit a wall. Launching the target into a wall will deal extra damage to them.

There are a number of conditions that must be met for an target to be launched by an attack. Only targets under a certain mass can be launched by an attack. This is defined based on the attack's force vector so different attacks can have different mass limits. Since mass is stored in a character's rigidbody, any targets without rigidbodies can't be launched. Launches will fail if the target's current body state can't be interrupted by Vehicle priority. Launches will fail on any targets that are immune to knockback. Launches will fail if you attempt to launch a target that was launched less than 0.3 seconds ago. Launches are hard-coded to fail on a select few targets. These include Mithrix, Voidling, False Son (Boss), Magma Worms, Overloading Worms, Scorch Wurms, Grovetender's homing projectiles, Newt, and Sandswept's Delta Construct.
# How To Implement
## DamageTypes
The simplest way to give a character the ability to launch targets is using the damage types provided by HedgehogUtils.Launch.DamageTypes. These will automatically attempt to launch the target hit assuming all conditions are met. Using the launchOnKill damage type, an attack can launch a target if that hit kills them. This will forcefully delay the target's death animation (Specifically anything in CharacterDeathBehavior OnDeath) until after the launch has ended since some targets would otherwise despawn instantly on death. Stats from the launching attack will be used to determine the stats of the launch itself.
* **Force Magnitude:** of the force vector will be used as the mass limit for the attack, only launching targets whose rigidbodies' mass is below the force magnitude. Light targets, such as ones that can be pulled by Loader's alt secondary, have a mass of 250 or less
* **Force Direction:** of the force vector will be used to determine the general direction the target will be launched. Using the damage types for launching also automatically applies aim adjustment to the launch, aiming away from the ground and toward other enemies.
* **Damage:** The damage dealt when the launched projectile hits another enemy is equal to the damage that triggered the launch. If the launched projectile hits a wall, the target will take damage equal to half of the damage that triggered the launch.
* **Crit:** All damage from the launched projectile will be a crit if the attack that triggered the launch was a crit
* **Proc Coefficient:** Proc coefficient will be a multiplier of the launch's duration. The higher the proc coefficient, the longer the launch projectile will last. If the proc coefficient of the move is below 0.3, the launch will fail.

There is also a DamageType called **removeLaunchAutoAim** which does exactly what it sounds like if that DamageType and one of the normal Launch DamageTypes are applied to the same attack.
## Manual
Using the LaunchManager class, you can use the Launch method to trigger launches manually. The method must be used server-side. Using the method directly will bypass the mass limit and any aim adjusting, and will let you have more direct control over the stats of the launch projectile.
### TargetCanBeLaunched
This method determines whether a given CharacterBody should be able to be launched. It checks for things like the launch body blacklist, knockback immunity, current body state interrupt priority, and whether the target has been launched very recently. There is an **out** parameter that returns the LaunchProjectileController that the target is currently in if they have been launched very recently. This method happens within LaunchManager.Launch. All launches, whether through damagetypes or called manually, must pass this check.
### AttackCanLaunch
This method determines whether an attack should be able to launch a given CharacterBody. This handles things like checking the mass of the target. This method is used to check if a target can be launched when hit by a move with a launch damagetype. This method itself does not check for the launch damagetypes, so feel free to use this method for any of your own implementations of launching
# Extra Technical Information
Targets that are currently being launched will be given the **launchedBuff**, aka "bdHedgehogLaunch". Checking for this buff is the easiest way to check if something is currently being launched.

If you're adding the ability to Launch to a skill, you can find the token for the Launch keyword in the **Language.cs** file

Launch uses Risk of Rain's VehicleSeat system, the same system used for Volcanic Egg, Eccentric Vase, and most modded survivors with command grabs. Though I refer to it as a launch _projectile_, it does not use any of Risk of Rain 2's built in projectile classes and won't be recognized as a projectile by in-game things, like Captain Microbots.

Launching a target that is already being launched will not create a new vehicle, instead it will redirect the current vehicle and update it with the stats of the new launch.