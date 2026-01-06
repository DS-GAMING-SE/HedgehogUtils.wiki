# How forms work
There are two parts of survivors that keep track of their forms. There's the FormComponent which keeps track of attempts to transform into forms. There's also the HedgehogUtilsForms EntityStateMachine which handles the form you're currently in. There is also another GameObject separate from the survivors called the FormHandler. It handles what happens when you transform as well as keeping track of any information shared between survivors, such as the number of times transformed per stage.
## FormDef
Stores some basic information about your Form. FormDefs must be created when the game is first opened and loading and cannot be made in the middle of gameplay. Use the Forms.CreateFormDef and fill in the information needed to create your FormDef. Then, use the FormCatalog.AddFormDefs() method to add any FormDefs you created to the catalog.

FormDefs store the following information...
### name
Name token of the form. This is an internal name and won't be seen by players. The actual name that players will see will be assigned in the Language.cs file.

### buff
The buff that will be applied when transformed. This should be a unique buff used only for this form.

### duration
Duration of the form in seconds. If 0 or less, the form will not have a timer.

### requiresItems
Whether the form requires having certain items to transform. The specific items will be defined later.

### shareRequirements
If transformation requirements, such as needed items and max amount of times you can transform, will be shared amongst all players. This allows players to transform if all items are collected but split up amongst players.

### consumeItems
Whether all the items needed to transform will be consumed on use.

### maxTransforms
The number of times a player is allowed to transform into this form per stage. If 0 or less, there is no limit.

### invincible
Whether players are invincible while transformed.

### flight
Whether players can fly while transformed. If your form allows flying, I highly recommend hooking RecalculateStats and increasing the acceleration stat, otherwise flying feels terrible.

### superAnimations
Whether Sonic (or other compatible characters) will have unique Super form animations while in this form.This includes "flying" in his idles and movement, as well as other animations made under the assumption that his quills are pointing up.

### formState
The entity state that handles the Form itself. Used on the HedgehogUtilsForms state machine.

### transformState
The entity state for the transforming animation. Used on the Body state machine.

### renderDictionary
A dictionary containing the material and mesh swaps for characters who have a unique change in appearance when transforming.

### handlerComponent
The type of FormHandler used to keep track of this form. Put typeof(FormHandler) here unless you need to custom make a formhandler. Custom handlers are usually for extra specific transforming requirements that aren't covered normally.

### allowedBodyList
What is allowed to transform into this form? Body names refer to the internal name of the survivor/enemy. Be sure to check the names because they often aren't the same as the real name of the character. This uses the AllowedBodyList struct, containing an array of strings (bodyNames) and a bool determining whether. The list is a white list (allow any on list) or not (deny any on list).

### defaultKeyBind
The default key bind for transforming into this form. If no key bind is set, then the form will not be able to be activated unless a custom way of activating it is implemented

### formIndex
THIS VALUE IS SET AUTOMATICALLY. The index of this FormDef in the FormCatalog. Use this if you need to network a FormDef. See the FormCatalog section for more information

### enabled
A function that decides whether the FormHandler of this form will be created at the beginning of the stage, thus making the form usable. Use this for any enabling or disabling of forms via config, artifacts, or any other arbitrary reason that would keep a form unobtainable for an entire stage or run. By default, this checks whether any player is playing as a character that is able to use the form using the AnySelectedSurvivorCanUseForm method. The Super form's Artifact of Chaos Emeralds uses this to disable the Super form.

## FormCatalog
All FormDefs created are kept in an array in the FormCatalog. All FormDefs need to be added when the game is opening. Once the FormCatalog is initialized, it cannot be changed. No FormDefs can be added, removed, or have their order in the array changed once initialized. FormDefs are ordered in the catalog in alphabetical order by name token. 

The index of the FormDef in the catalog, aka the FormIndex, is a constant number that can be used to identify a form. Use FormIndex if you need to network a FormDef. You can get a FormDef's FormIndex using the formIndex get-only property. You can get the FormDef from the index using the Forms.GetFormDef(FormIndex) method. NetworkingStuff.cs adds extensions for the NetworkWriter and NetworkReader classes letting you Write(FormIndex) and ReadFormIndex() for networking.
### FormComponent
This is a component put on any body that could theoretically transform into a form. It keeps track of what form you're in and reads inputs for when you are pressing the button to change into a certain form. It handles changing your mesh, material, and animations to transformed variants. It also adds ItemTracker components for each form that needs items to be activated. Since forms generally are only meant to be used by players, the component is disabled by default for most things that aren't player controlled.

This component also includes the OnFormChanged event. This event has two FormDefs, the first being the form you **used to** be in, and the second being the form you **are in now**.
## "HedgehogUtilsForms" EntityStateMachine
This is the entity state machine that is added to all characters that could theoretically transform into a form. This state machine always uses entity states subclasses of FormStateBase. Entity states used here are meant for any passive effects of a form. Making your own Entity State based on FormStateBase is a good way of adding whatever code you want to a form.
## FormHandler
The FormHandler is an object that exists by itself and is not attached to any characters. There is one for each FormDef. They are created at the start of each stage and always persist until the end of the stage. They keep track of information that includes all players, such as whether all players combined have enough items needed for a certain form and how many times collectively players have transformed into a certain form that stage.
# Creating a new Super form
If you want to create a mod that adds a new form, I highly recommend looking into this mod [BungusSuperForms](https://github.com/DS-GAMING-SE/BungusSuperFormsRoR2) I made as an example of how to make forms. This mod adds two new forms to the game and explains some technical details along the way. Feel free to copy the repository and build off of it if that helps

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
This is how you add survivor-specific changes to your appearance when transforming into a form (i.e. Sonic turning gold and his quills spiking up). This can be made for any survivor and any form. This is done using the AddSkinForForm method in Forms.cs. The method takes three parameters: the name token of the skin, the RenderReplacements, and a ref of the FormDef. This system, admittedly, kinda sucks and can only change the first default renderer in the character and won't affect any other renderers. If you want to change more renderers or do anything else unique with the visuals of your form's model, you should add a component to your character and write the code that can handle whatever changes you want directly.
### Render Replacements
The mesh and material for a form are stored in a struct called a RenderReplacement. These will replace a survivor's default mesh and default material in their CharacterModel's baseRendererInfos[0] when they transform. The mesh or material can be null if you don't want them to change when transforming.
### Example
Example of adding a new skin for the Super form.
```cs
HedgehogUtils.Forms.Forms.AddSkinForForm(
"DS_GAMING_EXAMPLE_SKIN_NAME_TOKEN", 
new RenderReplacements { material = yourMaterial, mesh = yourMesh }, 
ref Forms.superSonicDef);
```
## Animations
### Transforming Animation
Most transformation states (built off of GenericTransformationBase) use the "HedgehogUtilsTransform" animation state found in the "FullBody, Override" layer. If there is no "FullBody, Override" layer, it will default to the first layer.
### Animation Replacements
The super sonic animations are controlled by a float in the animator called "isSuperFloat". This value will only ever be 0 or 1, 1 being if you're in a super form. Use blend trees on your animations that will blend between the normal versions of your animations and the super versions of them.