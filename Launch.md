# Launch
Launch is the ability to temporarily turn enemies into projectiles. Launched enemies will be stunned and sent in a straight line damaging any enemies they run into. This will last for a variable amount of time or until they hit a wall. 

There are a number of conditions that must be met for an enemy to be launched by an attack. Only enemies under a certain mass can be launched by an attack. This is defined based on the attack's force vector so different attacks can have different mass limits. Since mass is stored in a character's rigidbody, any enemies without rigidbodies can't be launched. Launches are hard-coded to fail on a select few enemies. These include Mithrix, Voidling, False Son (Boss), Magma Worms, Overloading Worms, Scorch Wurms, and Newt.
# How To Implement
## DamageTypes
The simplest way to give a character the ability to launch enemies is using the damage types provided by HedgehogUtils.Launch.DamageTypes. These will automatically attempt to launch the enemy hit assuming all conditions are met. Using the launchOnKill damage type, an attack can launch an enemy if that hit kills them. This will forcefully delay the enemy's death animation (Specifically anything in CharacterDeathBehavior OnDeath)until after the launch has ended since some enemies despawn instantly on death. Stats from the launching attack will be used to determine the stats of the launch itself.
* **Force Magnitude:** of the force vector will be used as the mass limit for the attack, only launching enemies whose rigidbodies' mass is below the force magnitude. Light enemies, such as ones that can be pulled by Loader's alt secondary, have a mass of 250 or less
* **Force Direction:** of the force vector will be used to determine the general direction the enemy will be launched. Using the damage types for launching also automatically applies aim adjustment to the launch, aiming away from the ground and toward other enemies.
* **Damage:** The damage dealt when the launched enemy projectile is equal to the damage that triggered the launch
* **Crit:** The launched enemy projectile will be a crit if the attack that triggered the launch was a crit
* **Proc Coefficient:** Proc coefficient will be a multiplier of the launch's duration. The higher the proc coefficient, the longer the launch projectile will last. If the proc coefficient of the move is below 0.3, the launch will fail.
## Manual
Using the LaunchManager class, you can use the Launch method to trigger launches manually. The method must be used server-side. Using the method directly will bypass the mass limit and any aim adjusting.
# Extra Technical Information
Launch uses Risk of Rain's VehicleSeat system, the same system used for Volcanic Egg, Eccentric Vase, and most modded survivors with command grabs. Though I refer to it as a launch _projectile_, it does not use any of Risk of Rain 2's built in projectile classes and won't be recognized as a projectile by in-game things, like Captain Microbots.