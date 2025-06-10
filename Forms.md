# How forms work
There are two parts of survivors that keep track of their forms. There's the FormComponent which keeps track of attempts to transform into forms. There's also the HedgehogUtilsForms EntityStateMachine which handles the form you're currently in. There is also another GameObject separate from the survivors called the FormHandler. It handles what happens when you transform as well as keeping track of any information shared between survivors, such as the number of times transformed per stage.
## FormDef
Stores some basic information about your Form. FormDefs must be created when the game is first opened and loading and cannot be made in the middle of gameplay. Use the Forms.CreateFormDef and fill in the information needed to create your FormDef. Then, use the FormCatalog.AddFormDefs() method to add any FormDefs you created to the catalog.

FormDefs store the following information...

                // Name token of the form. This is an internal name and won't be seen by players
                // The actual name that players will see will be assigned in the Language.cs file
                name,

                // The buff that will be applied when transformed. This should be a unique buff used only for this form
                buff,

                // Duration of the form in seconds. If 0 or less, the form will not have a timer
                duration,

                // Whether the form requires having certain items to transform. These items will be defined later
                requiresItems,

                // If transformation requirements, such as needed items and max amount of times you can transform, will be shared amongst all players. 
                // This allows players to transform if all items are collected but split up amongst players
                shareRequirements,

                // Whether all the items needed to transform will be consumed on use
                consumeItems,

                // The number of times a player is allowed to transform into this form per stage. If 0 or less, there is no limit
                maxTransforms,

                // Whether players are invincible while transformed
                invincible,

                // Whether players can fly while transformed
                // If your form allows flying, I highly recommend hooking RecalculateStats and increasing the acceleration stat, otherwise flying feels terrible
                flight,

                // Whether Sonic will have his Super Sonic animations while in this form
                // This includes "flying" in his idles and movement, as well as other animations made under the assumption that his quills are pointing up
                superAnimations,

                // The entity state that handles the Form itself. Used on the SonicForms state machine
                formState,

                // The entity state for the transforming animation. Used on the Body state machine
                transformState,

                // A dictionary containing the material and mesh swaps for characters who have a unique change in appearance when transforming
                renderDictionary

                // The type of FormHandler used to keep track of this form.
                // Put typeof(FormHandler) here unless you need to custom make a formhandler
                // Custom handlers are usually for extra specific transforming requirements that aren't covered normally
                handlerComponent,

                // What is allowed to transform into this form? Body names refer to the internal name of the survivor/enemy
                // Be sure to check the names because they often aren't the same as the real name of the character
                // This uses the AllowedBodyList struct, containing an array of strings (bodyNames) and a bool determining whether
                // the list is a white list (allow any on list) or not (deny any on list)
                AllowedBodyList,

                // The default key bind for transforming into this form.
                // If no key bind is set, then the form will not be able to be activated unless a custom way of activating it is implemented
                defaultKeyBind

                // THIS VALUE IS SET AUTOMATICALLY. The index of this FormDef in the FormCatalog. Use this if you need to network a FormDef
                // See the FormCatalog section for more information
                formIndex
## FormCatalog
All FormDefs created are kept in an array in the FormCatalog. All FormDefs need to be added when the game is opening. Once the FormCatalog is initialized, it cannot be changed. No FormDefs can be added, removed, or have their order in the array changed once initialized. FormDefs are ordered in the catalog in alphabetical order by name token. 

The index of the FormDef in the catalog, aka the FormIndex, is a constant number that can be used to identify a form. Use FormIndex if you need to network a FormDef. You can get a FormDef's FormIndex using the formIndex get-only property. You can get the FormDef from the index using the Forms.GetFormDef(FormIndex) method. NetworkingStuff.cs adds extensions for the NetworkWriter and NetworkReader classes letting you Write(FormIndex) and ReadFormIndex() for networking.
### FormComponent
This is a component put on any body that could theoretically transform into a form. It keeps track of what form you're in and reads inputs for when you are pressing the button to change into a certain form. It handles changing your mesh, material, and animations to transformed variants. It also adds ItemTracker components for each form that needs items to be activated. Since forms generally are only meant to be used by players, the component is disabled by default for most things that aren't player controlled.

This component also includes the OnFormChanged event. This event has two FormDefs, the first being the form you **used to** be in, and the second being the form you **are in now**.
## "HedgehogUtilsForms" EntityStateMachine
This is the entity state machine that is added to all characters that could theoretically transform into a form. This state machine always uses entity states subclasses of FormStateBase. Entity states used here are meant for any passive effects of a form. Making your own FormStateBase is a good way of adding whatever code you want to a form.
## FormHandler
The FormHandler is an object that exists by itself and is not attached to any characters. There is one for each FormDef. They are created at the start of each stage and always persist until the end of the stage. They keep track of information that includes all players, such as whether all players combined have enough items needed for a certain form and how many times collectively players have transformed into a certain form that stage.
# Creating a new Super form
If you want to create a mod that adds a new form, I highly recommend starting from this example mod **(not on github yet so I don't have a link)**. This mod adds two new forms to the game and explains some technical details along the way.

The short answer on how to make a new form is this
1. Create a new buff that will be used for your form. Any stat changes from the form should be applied through this buff.
2. Create a new entity state to be used in the HedgehogUtilsForms entity state machine. 
3. Use the HedgehogUtils.Forms.Forms.CreateFormDef() method to create your FormDef and fill in all the necessary information. If you want your form to require having certain items, those items will be defined later
4. Once your FormDef(s) are created, use the HedgehogUtils.Forms.FormCatalog.AddFormDefs() method to add them to the catalog
5. Using a method with the [SystemInitializer(typeof(ItemCatalog))] attribute above it, define the neededItems of your FormDef(s). Look into how to use the SystemInitializer attribute. It is important since we need to define what items are needed for forms after all items have been loaded
# Adding Super form support to a survivor
By default, all bodies that pass a bare minimum couple of checks will be given a FormComponent and will be able to transform into any form they're allowed to. These are ways you can add optional extra flair to one of your own Survivors when they transform
# Custom Support For Forms
## Custom Model
This is how you add survivor-specific changes to your appearance when transforming into a form (i.e. Sonic turning gold and his quills spiking up). This can be made for any survivor and any form. This is done using the AddSkinForForm method in Forms.cs. The method takes three parameters: the name token of the skin, the RenderReplacements, and a ref of the FormDef.
### Render Replacements
The mesh and material for a form are stored in a struct called a RenderReplacement. These will replace a survivor's default mesh and default material in their CharacterModel's baseRendererInfos[0] when they transform. The mesh or material can be null if you don't want them to change when transforming.
### Example
Example of adding a new skin for the Super form.
```
HedgehogUtils.Forms.Forms.AddSkinForForm(
"DS_GAMING_EXAMPLE_SKIN_NAME_TOKEN", 
new RenderReplacements { material = yourMaterial, mesh = yourMesh }, 
ref Forms.superSonicDef);
```
## Super Animation Replacements
The super sonic animations are controlled by a float in the animator called "isSuperFloat". This value will only ever be 0 or 1, 1 being if you're in a super form. Use blend trees on your animations that will blend between the normal versions of your animations and the super versions of them.
## Chaos Emerald Spawning
By default, Chaos Emeralds will only spawn during a run if someone is playing as a Sonic character. This is determined using the HedgehogUtils.Forms.SuperForm.SuperFormDef's chaosEmeraldSpawningBodies array that contains a list of body names of survivors that should spawn Chaos Emeralds. At any point in time after HedgehogUtils has loaded, use the AddChaosEmeraldSpawningCharacter method to add the body name of your survivor if you want them to spawn Chaos Emeralds.