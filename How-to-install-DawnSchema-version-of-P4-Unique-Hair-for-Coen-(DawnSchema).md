**Contents**

1. Installing the files
2. Pick your hairstyle (Human and Vampire)
3. Changing the hair colour *(optional)*
4. Changing the eyebrow and scalp colour *(optional)*
5. Compatibility and modder slots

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

**Updating from previous versions?**

Updating this mod manually? You can copy the new files over the old ones. If you changed your hair colour before, you will need to pick it again from `3 Hair Colour` (step 3) as the update resets it.

Updating from the old DT_Garments version? Remove all the old DT_Garment pak mods from:

`Dawnwalker\Content\Paks\~mods`

Your choices for steps 2 to 4 are in the `2 Hairstyle`, `3 Hair Colour` and `4 Scalp and Eyebrow Colour` folders of the mod download.

---

# 2. Pick your Hairstyle (Human and Vampire)

The hairs are set up as human and vampire, so you can have a different hair for each form or the same one.

**Mod managers** - pick a Human and a Vampire hairstyle on the first page of the installer. If you want to change it later, reinstall the mod and pick again.

**Manual install** - no editing needed:

1. Open `2 Hairstyle` in the download, then Human, then the folder for the hair you want, for example **Marat**.
2. Copy the `HairChoice_Coen_Human.json` inside it to the folder below, replacing the one already there:

   `Dawnwalker\Binaries\Win64\ue4ss\Mods\DawnSchema\mods\P4_CoenUniqueHair\dataasset`
3. Do the same from `2 Hairstyle` > Vampire folder for the `HairChoice_Coen_Vampire.json`.

## If you would rather edit the files yourself

1. Open `HairChoice_Coen_Human.json` in the dataasset folder with a text editor (Notepad, Notepad++ or VS Code).
2. Use find and replace (**Ctrl+H**) to change HMFACE_Coen_Haircuts_A to the Human ID of the hair you want from the table below.
   **Make sure you use Replace All and not Replace,** as it appears more than a couple times in the files.
3. Do the same in `HairChoice_Coen_Vampire.json`, changing HMFACE_Vampire_Coen_Haircuts_A to the Vampire ID you want.
4. Save both files.

*If you have changed it before, replace the ID you picked last time instead.*

**Human**

    Hair                        ID
    Coen (default)              HMFACE_Coen_Haircuts_A
    Ambrus                      HMFACE_Human_Ambrus_Haircuts_A
    Marat                       HMFACE_Human_Marat_Haircuts_A
    Marat Over the Shoulders    HMFACE_Human_Marat_Haircuts_C_OverShoulder
    Commoner B                  HMFACE_Human_Commoner_Haircuts_B
    Commoner D                  HMFACE_Human_Commoner_Haircuts_D_01
    Vicho                       HMFACE_Human_Vicho_Haircuts_01

**Vampire**

    Hair                        ID
    Coen (default)              HMFACE_Vampire_Coen_Haircuts_A
    Ambrus                      HMFACE_Vampire_Ambrus_Haircuts_A
    Marat                       HMFACE_Vampire_Marat_Haircuts_A
    Marat Over the Shoulders    HMFACE_Vampire_Marat_Haircuts_C_OverShoulder
    Commoner B                  HMFACE_Vampire_Commoner_Haircuts_B
    Commoner D                  HMFACE_Vampire_Commoner_Haircuts_D_01
    Vicho                       HMFACE_Vampire_Vicho_Haircuts_01

---

# 3. Changing the Hair Colour (optional)

Each form can have its own hair colour, and each hair has its own list of colours.

**Mod managers** - once you've picked your hairstyles, the installer will show you the colours for those hairs. Choose **Default** if you want Coen's hair colour. If you pick a custom colour, the installer will also install the custom colours pak for you.

**Manual install** - no editing needed:

1. Custom colours need the colours pak. Copy the `Dawnwalker` folder from `Custom Colours (for 3 and 4)` into your game directory, the same way as `1 Required`. You only need to do this once, and it covers the hair, scalp and eyebrow colours.
2. Open `3 Hair Colour` in the download, then Human, then the hair you picked, then the colour you want. For example `3 Hair Colour` > Human > Marat > Blonde.
3. Copy the file inside it, for example `HairEntry_Marat.jsonc`, to the folder below, replacing the one already there:

   `Dawnwalker\Binaries\Win64\ue4ss\Mods\DawnSchema\mods\P4_CoenUniqueHair\raw`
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
                    "/Game/_Dawnwalker/Characters/Humans/Hair/Haircuts/HMFACE_Coen_Haircuts_A/Materials/MI_HMFACE_Coen_Haircuts_A_S0_v2.MI_HMFACE_Coen_Haircuts_A_S0_v2" // <-- if you want a different hair colour swap this to one from below. Requires zzz_P4_UniqueColours pak mod in your ~mods folder.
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

These give the scalp and eyebrows the same colour. If you want to go back to Coen's own colours, delete the `MO_Coen` file for that form.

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

**Colour names** (use the full name with the underscore, for example `Dark_Grey`, not just `Grey`):
Default, Ambrus, Anca, Blonde, Brown, Dark_Brown, Dark_Grey, Light_Grey, Silver, Strawberry_Blonde, White, …and more: every colour in `4 Scalp and Eyebrow Colour` (with an underscore instead of a space).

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
