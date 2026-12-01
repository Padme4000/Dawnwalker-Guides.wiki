This tutorial will go over converting a vanilla hair into a new custom hair slot. This way you can edit the hair without ever effecting the original vanilla hair.

This guide does assume you already know how to extract the files from the game.

## Tools

- UAssetGUI - https://github.com/atenfyr/UAssetGUI
- FModel - https://github.com/4sval/FModel
- Retoc - https://github.com/trumank/retoc
- DawnSchema - https://github.com/Okaetsu/DawnSchema/releases

# Creating the Mod

Start with creating your mods folders. Starting with a custom name such as the mod name as the first folder. Then:

`Dawnwalker/Content/_Dawnwalker/Characters`

I go up to characters to do it simliar to the game, plus it makes some of the later steps a bit easier too. Then you can create custom folders for your hair. 

As an example:

`P4_CustomHair_01/Dawnwalker/Content/_Dawnwalker/Characters/Padme/P4_CH_01` you don't want your full folder path to have full words so you don't reach the character limit on your OS. So CustomHair in mine then becomes CH.

## What files we need

The game has two file types for hairs. Skeletal shortened to SK or ChaosClothAssets shortened to CA.

As far as I am aware upon creating this guide ChaosClothAssets are still not moddable.

We'll use Ambrus hair as a base for our files.

`Dawnwalker/Content/_Dawnwalker/Characters/Humans/Hair/Haircuts/HMFACE_Ambrus_Haircuts_A/`

Ambrus's folder has 4 asset types worth duplicating for a new custom slot:
- `SK_HMFACE_Ambrus_Haircuts_A` — SkeletalMesh
- `CA_HMFACE_Ambrus_Haircuts_A` — ChaosClothAsset
- `PHYS_HMFACE_Ambrus_Haircuts_A_Sim` — Physics Asset
- `Materials/MI_HMA_Ambrus_Hair` — Material

If you want custom textures, then these as well:
- `T_HMA_Ambrus_Hair_A`
- `T_HMA_Ambrus_Hair_UDR`

While SK is the best format currently I will go through creating a custom file of each of these files.

If making a SK you only need that and the MI. 

If making a CA you need that, PHYS and MI.

Copy the files you need into your own mod folder away from the game files.

If you want to copy how vanilla does it, have a hair folder then a Materials + Textures folder nested in your hair folder.

# Editing the Files

Rename the uasset and uexp files to a custom name such as `SK_HMFACE_Ambrus_Haircuts_A` to `SK_HMFACE_P4_CH_01` and `MI_HMA_Ambrus_Hair` to `MI_HMA_P4_CH_01`

## Editing the Skeletal Mesh (SK) File

Now drag the uasset onto UAssetGUI.

In the General Information update the PackageName to your custom path + file name. If you created it after Characters you should be fine copy and pasting from that point. Make sure not to use \ and instead use /.

So `/Game/_Dawnwalker/Characters/Humans/Hair/Haircuts/HMFACE_Ambrus_Haircuts_A/SK_HMFACE_Ambrus_Haircuts_A` becomes your custom path. For example `/Game/_Dawnwalker/Characters/Padme/P4_CH_01/SK_HMFACE_P4_CH_01`

Now copy that whole path so when we go into the Name Map tab you can just paste that into the relevant sections.

Scroll in the Name Map tab until you find the same old path and paste over it with our new path. Also replace the SK name too. So in this example `SK_HMFACE_Ambrus_Haircuts_A` becomes `SK_HMFACE_P4_CH_01` like we did for our file renames.

### If you are making a copy of the Material (MI) too

In the Name Map tab, for the path `/Game/_Dawnwalker/Characters/Humans/Hair/Haircuts/HMFACE_Ambrus_Haircuts_A/Materials/MI_HMA_Ambrus_Hair`

Change that to your custom path to your material if you made a copy of it.

For example `/Game/_Dawnwalker/Characters/Padme/P4_CH_01/Materials/MI_HMA_P4_CH_01`

And change the individual reference of the material to the new name too. So `MI_HMA_Ambrus_Hair` to `MI_HMA_P4_CH_01`

## Editing the Material

Now open your MI in UAssetGUI following the same method.

Using the examples:

`/Game/_Dawnwalker/Characters/Humans/Hair/Haircuts/HMFACE_Ambrus_Haircuts_A/Materials/MI_HMA_Ambrus_Hair` becomes `/Game/_Dawnwalker/Characters/Padme/P4_CH_01/Materials/MI_HMA_P4_CH_01`

In both the General Information tab and Name Map tab.

And `MI_HMA_Ambrus_Hair` to `MI_HMA_P4_CH_01`in the Name Map tab.

**WIP tutorial will likely add images as well for reference**

### If you are making a copy of the Textures

There is a benefit to not editing the textures, in that other mods that create hair colours based around vanilla materials will work for your hairs too. Though I will be sharing the values I use in my mod so if you want the same colours for custom textures you can.

# DT_Garments adding a new row

Install DawnSchema if you haven't already.

`C:/Program Files (x86)/Steam/steamapps/common/The Blood of Dawnwalker/Dawnwalker/Binaries/Win64/ue4ss/Mods/DawnSchema/Mods`

Create a folder here, for example mine is `P4_CoenUniqueHair` and inside this folder create another folder called `raw` this is where tables go. Now create a .json. Name it whatever you want. I usually name it `HairEntry_HairName` and if making an entry for vampire too `HairEntry_HairName_Vampire`

```json
{
    "DT_Garments": {
        "HMFACE_Human_Commoner_Haircuts_B": { //Human Entry
            "Slot": "EAppearanceSlot::Headgear",
            "Mesh": {
                "BodyHideMask": 0,
                "BodyShadowHideMask": 0,
                "ArmBodyMask": 0,
                "TorsoBodyMask": 0,
                "LegBodyMask": 0,
                "GarmentHideMask": 0,
                "GauntletIndex": 255,
                "Mesh": "/Game/_Dawnwalker/Characters/Padme/Commoner_B/CA_HMFACE_Custom_Commoner_Haircuts_B.CA_HMFACE_Custom_Commoner_Haircuts_B",
                "OverrideMaterials": [
                    "/Game/_Dawnwalker/Characters/Padme/Commoner_B/Material/MI_HMFACE_Custom_Commoner_Haircuts_B.MI_HMFACE_Custom_Commoner_Haircuts_B" // 
<-- if you want a different hair colour swap this to one from below. Requires zzz_P4_UniqueColours pak mod in your ~mods folder
                ]
            }
        }
    }
}
```

The above example is my Commoner B unique entry. The //Human Entry just being the note so users will know that is the human version. Not needed if you plan on only doing one per hair.

// <-- if you want a different hair colour swap this to one from below. Requires zzz_P4_UniqueColours pak mod in your ~mods folder

Is there, as if using vanilla materials/textures then a user could use any mod making new hair colours for a hair and change it to that colour via the `OverrideMaterials` path. Like done in my mod.

`HMFACE_Human_Commoner_Haircuts_B` is the name of your entry. To make it truly unique I do suggest actually adding a prefix of your username after `HMFACE_` so for example if I was making my mod from scratch again I would change it to `HMFACE_P4_Human_Commoner_Haircuts_B`

The other values up until Mesh you do not need to edit. Not sure they are needed for new entries but I wanted to copy the vanilla entries as much as possible.
