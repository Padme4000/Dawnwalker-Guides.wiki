**Contents**

The mod can be found [here](https://www.nexusmods.com/thebloodofdawnwalker/mods/442).

1. [Installing the files](https://github.com/Padme4000/Dawnwalker-Guides/wiki/How-to-install-DawnSchema-version-of-P4-Unique-Hair-for-Coen#1-installing-the-files)
2. [Pick your hairstyle (Human and Vampire)](https://github.com/Padme4000/Dawnwalker-Guides/wiki/How-to-install-DawnSchema-version-of-P4-Unique-Hair-for-Coen#2-pick-your-hairstyle-human-and-vampire)
3. [Changing the hair colour *(optional)*](https://github.com/Padme4000/Dawnwalker-Guides/wiki/How-to-install-DawnSchema-version-of-P4-Unique-Hair-for-Coen#3-changing-the-hair-colour-optional)
4. [Changing the eyebrow and scalp colour *(optional)*](https://github.com/Padme4000/Dawnwalker-Guides/wiki/How-to-install-DawnSchema-version-of-P4-Unique-Hair-for-Coen#4-changing-the-scalp-and-eyebrow-colours-optional)
5. [Compatibility and modder slots](https://github.com/Padme4000/Dawnwalker-Guides/wiki/How-to-install-DawnSchema-version-of-P4-Unique-Hair-for-Coen#5-compatibility)

Everything after Steps 1 and 2 is entirely optional. If you want Coen to have his vanilla hair colour you only need steps 1 and 2.

---

# 1. Installing the Files

**DawnSchema**

First you need to install DawnSchema (https://github.com/Okaetsu/DawnSchema/releases) from github into your game directory, example below:

`C:\Program Files (x86)\Steam\steamapps\common\The Blood of Dawnwalker\Dawnwalker\Binaries\Win64`

It has a version of UE4SS built with it currently due to needing to fix something for the build.

To find the game folder, in steam right click on the game > manage > browse local files

<img width="450" alt="2026-12-01_18h16_02" src="https://github.com/user-attachments/assets/db2e1215-8f58-455c-995b-3fd81309d559" />

**Download:**

- `P4_CoenUniqueHair (DawnSchema)` - **Required.** This is the main mod, it includes the unique npc hairs and the optional colours.

**Mod managers**

Install the download and pick your options in the installer.

**Manual install**

This is what is included the zip of `P4_CoenUniqueHair (DawnSchema)`

<img width="310" alt="2026-12-01_18h18_23" src="https://github.com/user-attachments/assets/af98de71-2557-4d6b-a302-c477fdd2eaaa" />

1. In the main download, open `1 Required` and copy the `Dawnwalker` folder into your game directory, example below:

   `C:\Program Files (x86)\Steam\steamapps\common\The Blood of Dawnwalker`

<img width="2560" alt="2026-12-01_18h23_15" src="https://github.com/user-attachments/assets/56a6a31c-6286-4fbf-8447-3c26b710136c" />

   If it asks to merge the folders, say yes. This places all the files where they need to be.

Your choices for steps 2 to 4 are in the `2 Hairstyle`, `3 Hair Colour` and `4 Scalp and Eyebrow Colour` folders of the mod download.

---

# 2. Pick your Hairstyle (Human and Vampire)

The hairs are set up as human and vampire, so you can have a different hair for each form or the same one for each form.

**Mod managers** - pick a Human and a Vampire hairstyle on the first page of the installer. If you want to change it later, reinstall the mod and pick again.

**Manual install** - no editing needed:

1. Open `2 Hairstyle` in the download, then Human, then the folder for the hair you want, for example **Marat**.

<img width="246" alt="2026-12-01_20h26_44" src="https://github.com/user-attachments/assets/14587345-8268-4a14-82f7-a21dd61c23c2" />

2. Copy the `HairChoice_Coen_Human.json` inside it to the folder below, replacing the one already there:

   `Dawnwalker\Binaries\Win64\ue4ss\Mods\DawnSchema\mods\P4_CoenUniqueHair\dataasset`

<img width="1405" alt="2026-12-01_20h39_11" src="https://github.com/user-attachments/assets/790e36cf-c065-474e-a4d0-b50730d7862f" />

3. Do the same from `2 Hairstyle` > Vampire folder for the `HairChoice_Coen_Vampire.json`.

## If you would rather edit the files yourself

1. Open `HairChoice_Coen_Human.json` in the dataasset folder with a text editor (Notepad, Notepad++ or VS Code).
2. Use find and replace (**Ctrl+H**) to change HMFACE_Coen_Haircuts_A to the Human ID of the hair you want from the table below.
   **Make sure you use Replace All and not Replace just one,** as it appears more than a couple times in the files.
  - image example is in Visual Studio. type the existing `RowName` in this instance `HMFACE_Coen_Haircuts_A` into the top box. in the second box copy the name from the table below. Then hit the replace all button, highlighted with a red box in the image below.
<img width="1392" alt="2026-12-01_20h47_39" src="https://github.com/user-attachments/assets/4df43694-98a3-4b34-99a0-b9364ac7b0d6" />

3. Do the same in `HairChoice_Coen_Vampire.json`, changing HMFACE_Vampire_Coen_Haircuts_A to the Vampire ID you want.
4. Save both files.

*If you have changed it before, replace the ID you picked last time instead.*

**Human**

|    Hair                        |ID|
| ---------- | --------- |
|    Coen (default)              |HMFACE_Coen_Haircuts_A|
|    Ambrus                      |HMFACE_Human_Ambrus_Haircuts_A|
|    Marat                       |HMFACE_Human_Marat_Haircuts_A|
|    Marat Over the Shoulders    |HMFACE_Human_Marat_Haircuts_C_OverShoulder|
|    Commoner B                  |HMFACE_Human_Commoner_Haircuts_B|
|    Commoner D                  |HMFACE_Human_Commoner_Haircuts_D_01|
|    Vicho                       |HMFACE_Human_Vicho_Haircuts_01|

**Vampire**

|    Hair                        |ID|
| ---------- | --------- |
|    Coen (default)              |HMFACE_Vampire_Coen_Haircuts_A|
|    Ambrus                      |HMFACE_Vampire_Ambrus_Haircuts_A|
|    Marat                       |HMFACE_Vampire_Marat_Haircuts_A|
|    Marat Over the Shoulders    |HMFACE_Vampire_Marat_Haircuts_C_OverShoulder|
|    Commoner B                  |HMFACE_Vampire_Commoner_Haircuts_B|
|    Commoner D                  |HMFACE_Vampire_Commoner_Haircuts_D_01|
|    Vicho                       |HMFACE_Vampire_Vicho_Haircuts_01|

---

# 3. Changing the Hair Colour (optional)

Each form can have its own hair colour, and each hair has its own list of colours.

**Mod managers** - once you've picked your hairstyles, the installer will show you the colours for those hairs. Choose **Default** if you want Coen's hair colour. If you pick a custom colour, the installer will also install the custom colours pak for you.

**Manual install** - no editing needed:

1. Custom colours need the colours pak. Copy the `Dawnwalker` folder from `Custom Colours (for 3 and 4)` into your game directory, the same way as `1 Required`. You only need to do this once, and it covers the hair, scalp and eyebrow colours.
<img width="283" alt="2026-12-01_20h55_21" src="https://github.com/user-attachments/assets/74e31aea-36d4-4da3-9d8d-5e38d29fab53" />

2. Open `3 Hair Colour` in the download, then Human, then the hair you picked, then the colour you want. For example `3 Hair Colour` > Human > Marat > Blonde.
<img width="241" alt="2026-12-01_20h56_05" src="https://github.com/user-attachments/assets/36b6e7fe-202e-4c45-8134-52b136ece7b7" />

3. Copy the file inside it, for example `HairEntry_Marat.jsonc`, to the folder below, replacing the one already there:

   `Dawnwalker\Binaries\Win64\ue4ss\Mods\DawnSchema\mods\P4_CoenUniqueHair\raw`

<img width="1060" alt="2026-12-01_21h02_39" src="https://github.com/user-attachments/assets/d2ef0cbf-3a09-4579-927a-b32174a74db0" />

4. If you want to change the vampire hair colour too, do the same from `3 Hair Colour` > Vampire folder.

*If you want the default colour back, copy the file from that hair's Default folder.*

## If you would rather edit the files yourself

1. Open the `HairEntry_` file in the raw folder for the hair and form you picked. For example `HairEntry_Marat.jsonc` for human Coen with Marat's hair, or `HairEntry_Marat_Vampire.jsonc` for vampire Coen.
2. Each file lists all the available colours at the bottom, starting with the default hair colour.
3. The line you need to change will have this comment next to it:

   `// <-- if you want a different hair colour swap this to one from below.`

   Copy the path of the colour you want and paste it over the path on that line. Only change the text between the quote marks and leave everything else as it is.
   I have added this comment as some hairs use multiple materials, so only change the line that has it.
   *Marat's hair doesn't have a path on that line, just **[ ]**. For Marat, paste the colour path inside the brackets with its quote marks.*
4. Save the file.

**Example: Vampire Coen with Silver hair**

In **HairEntry_Coen_Vampire.jsonc** you would change:

`"/Game/_Dawnwalker/Characters/Humans/Hair/Haircuts/HMFACE_Coen_Haircuts_A/Materials/MI_HMFACE_Coen_Haircuts_A_S0_v2.MI_HMFACE_Coen_Haircuts_A_S0_v2"`

to:

`"/Game/_Dawnwalker/Characters/Padme/Coen/Material/HC/MI_Custom_Coen_HC_Silver.MI_Custom_Coen_HC_Silver"`

This is what the human entry looks like:

```jsonc
{
    "DT_Garments": {
        "HMFACE_Coen_Haircuts_A": { // Human entry uses his vanilla entry
            "Slot": "EAppearanceSlot::Headgear",
            "Mesh": {
                "BodyHideMask": 0,
                "BodyShadowHideMask": 0,
                "ArmBodyMask": 0,
                "TorsoBodyMask": 0,
                "LegBodyMask": 0,
                "GarmentHideMask": 0,
                "GauntletIndex": 255,
                "Mesh": "/Game/_Dawnwalker/Characters/Humans/Hair/Haircuts/HMFACE_Coen_Haircuts_A/CA_HMFACE_Coen_Haircuts_A.CA_HMFACE_Coen_Haircuts_A",
                "OverrideMaterials": [
                    "/Game/_Dawnwalker/Characters/Humans/Hair/Haircuts/HMFACE_Coen_Haircuts_A/Materials/MI_HMFACE_Coen_Haircuts_A_S0_v2.MI_HMFACE_Coen_Haircuts_A_S0_v2" 
// <-- if you want a different hair colour swap this to one from below. Requires zzz_P4_UniqueColours pak mod in your ~mods folder.
                ]
            }
        }
    }
}

// Default Coen Hair Colour "/Game/_Dawnwalker/Characters/Humans/Hair/Haircuts/HMFACE_Coen_Haircuts_A/Materials/MI_HMFACE_Coen_Haircuts_A_S0_v2.MI_HMFACE_Coen_Haircuts_A_S0_v2"
// Black "/Game/_Dawnwalker/Characters/Padme/Coen/Material/HC/MI_Custom_Coen_HC_Black.MI_Custom_Coen_HC_Black"
// Blonde "/Game/_Dawnwalker/Characters/Padme/Coen/Material/HC/MI_Custom_Coen_HC_Blonde.MI_Custom_Coen_HC_Blonde"
// Brown "/Game/_Dawnwalker/Characters/Padme/Coen/Material/HC/MI_Custom_Coen_HC_Brown.MI_Custom_Coen_HC_Brown"
// Dark Blonde "/Game/_Dawnwalker/Characters/Padme/Coen/Material/HC/MI_Custom_Coen_HC_Dark_Blonde.MI_Custom_Coen_HC_Dark_Blonde"
// Dark Brown "/Game/_Dawnwalker/Characters/Padme/Coen/Material/HC/MI_Custom_Coen_HC_Dark_Brown.MI_Custom_Coen_HC_Dark_Brown"
// Dark Grey "/Game/_Dawnwalker/Characters/Padme/Coen/Material/HC/MI_Custom_Coen_HC_Dark_Grey.MI_Custom_Coen_HC_Dark_Grey"
// Silver "/Game/_Dawnwalker/Characters/Padme/Coen/Material/HC/MI_Custom_Coen_HC_Silver.MI_Custom_Coen_HC_Silver"
// ...and more colours
```

---

# 4. Changing the Scalp and Eyebrow Colours (optional)

*If you want Coen's default colours you can skip this step.*

**Mod managers** - choose a colour in the installer, or `Default` to keep Coen's own colours. If you pick a colour, the installer will also install the custom colours pak for you.

**Manual install**

1. If you haven't already, copy the `Dawnwalker` folder from `Custom Colours (for 3 and 4)` into your game directory (see step 3).
2. The `4 Scalp and Eyebrow Colour` folder includes pre-made scalp and eyebrow colours for the human and vampire form of Coen. Grab the `MO_Coen_Human.json` and/or `MO_Coen_Vampire.json` of the colour you want, and paste them into:

   `Dawnwalker\Binaries\Win64\ue4ss\Mods\DawnSchema\mods\P4_CoenUniqueHair\dataasset`

<img width="280" alt="2026-12-01_21h09_37" src="https://github.com/user-attachments/assets/0598cfe4-c74d-4e8f-97c2-2d7ebb1c48f1" />

If you ever want to reset both scalp and eyebrows to default, delete the `MO_Coen_Human.json` and `MO_Coen_Vampire.json` from the **dataasset** folder in your game installation location if you want to reset it for both forms. If you want to reset it for one form, delete only the human or vampire `MO_Coen____.json`.

## Only Eyebrows or Different Colour Eyebrows to Scalp

The caveat with the pre-made options is if you want a different eyebrow colour to the scalp, you do still need to edit that manually. As sadly it would be way too many options to create to account for the different eyebrow and scalp colour combinations.

1. First set the scalp colour like above.
2. Open `MO_Coen_Human.json` and `MO_Coen_Vampire.json` in the **dataasset** folder.
3. The eyebrows are the _FacialHair lines. The colour name is in each line 3 times, for example:

   `Default/MI_HMA_Coen_Default_FacialHair.MI_HMA_Coen_Default_FacialHair`

   Change all 3 to the colour you want, for example **Dark_Grey**:

   `Dark_Grey/MI_HMA_Coen_Dark_Grey_FacialHair.MI_HMA_Coen_Dark_Grey_FacialHair`

   If you only want to change the scalp, set the eyebrows back to `Default`.

4. Do this in both files, then save.

**Colour names** (use the full name with the underscore, for example `Dark_Grey`, not just `Grey`). If replacing full colours. Use the Colour Names column in the below table for that.

For replacing eyebrows replace the part after `/Game/_Dawnwalker/Characters/Padme/Coen/Material/HC/` with one of the Eyebrow paths in the table below.
  - for example replacing `Default/MI_HMA_Coen_Default_FacialHair.MI_HMA_Coen_Default_FacialHairto ` with `Ambrus/MI_HMA_Coen_Ambrus_FacialHair.MI_HMA_Coen_Ambrus_FacialHair` or reverse if you wanted Ambrus scalp but default eyebrows.

|    Colour  Names                      |Eyebrow Path|
| ---------- | --------- |
| Default | Default/MI_HMA_Coen_Default_FacialHair.MI_HMA_Coen_Default_FacialHair |
| Ambrus | Ambrus/MI_HMA_Coen_Ambrus_FacialHair.MI_HMA_Coen_Ambrus_FacialHair |
| Anca | Anca/MI_HMA_Coen_Anca_FacialHair.MI_HMA_Coen_Anca_FacialHair |
| Blonde | Blonde/MI_HMA_Coen_Blonde_FacialHair.MI_HMA_Coen_Blonde_FacialHair |
| Brown | Brown/MI_HMA_Coen_Brown_FacialHair.MI_HMA_Coen_Brown_FacialHair |
| Dark_Brown | Dark_Brown/MI_HMA_Coen_Dark_Brown_FacialHair.MI_HMA_Coen_Dark_Brown_FacialHair |
| Dark_Grey | Dark_Grey/MI_HMA_Coen_Dark_Grey_FacialHair.MI_HMA_Coen_Dark_Grey_FacialHair |
| Green | Green/MI_HMA_Coen_Green_FacialHair.MI_HMA_Coen_Green_FacialHair |
| Light_Grey | Light_Grey/MI_HMA_Coen_Light_Grey_FacialHair.MI_HMA_Coen_Light_Grey_FacialHair |
| Orange | Orange/MI_HMA_Coen_Orange_FacialHair.MI_HMA_Coen_Orange_FacialHair |
| Purple | Purple/MI_HMA_Coen_Purple_FacialHair.MI_HMA_Coen_Purple_FacialHair |
| Red | Red/MI_HMA_Coen_Red_FacialHair.MI_HMA_Coen_Red_FacialHair |
| RedBlack | RedBlack/MI_HMA_Coen_RedBlack_FacialHair.MI_HMA_Coen_RedBlack_FacialHair |
| Silver | Silver/MI_HMA_Coen_Silver_FacialHair.MI_HMA_Coen_Silver_FacialHair |
| Strawberry_Blonde | Strawberry_Blonde/MI_HMA_Coen_Strawberry_Blonde_FacialHair.MI_HMA_Coen_Strawberry_Blonde_FacialHair |
| White | White/MI_HMA_Coen_White_FacialHair.MI_HMA_Coen_White_FacialHair |

If you ever want to reset both scalp and eyebrows to default, delete the `MO_Coen_Human.json` and `MO_Coen_Vampire.json` from the **dataasset** folder in your game installation location if you want to reset it for both forms. If you want to reset it for one form, delete only the human or vampire `MO_Coen____.json`.

---

# 5. Compatibility

This version of the mod is compatible with other mods that edit the `DT_Garments`, `AppearanceBase` and `CharacterBodyPresets`. As long as they aren't editing the exact same line.

While DawnSchema does make it more easily compatible, if two mods are editing the same lines there can still be conflicts. Example below:

## Eye Mods for Coen

- Eye mods that replace the eye materials themselves will still work.
- Eye mods using the `CharacterBodyPresets` will sadly clash with the `MO_Coen_Human` and `MO_Coen_Vampire` files, even with me using DawnSchema. That is because all the `OverrideMaterials` need listing in their correct slot order.
    - Those two files are only installed if you pick a custom scalp or eyebrow colour, so if you keep Coen's default colours there is no clash.
    - However, I am more than okay with someone making a patch for this mod including my entry changes, but then you will need to edit their json for the eyebrow and scalp colours.
    - Their mod must also be named something after the letter **P** to safely override this mod.
