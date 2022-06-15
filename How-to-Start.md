## Installation

TMP3D is shipped as Unity package. At the moment, the package is not hosted in any registry and must be installed via the package manager.
Even though this means that you have to repeat the steps below to update your package it is a fairly easy process.

![PackageInstallation](https://user-images.githubusercontent.com/65419234/167270188-99300531-ec7e-45ea-89d9-612ec1d37eaf.png)
1. Open the package manager in Unity from `Window>Package Manager`
2. Select the `+` dropdown button in the top-left corner of the package manager
3. Select `Add package from git URL...`
4. Enter `https://github.com/Ikaroon/TMP3D.git` as url and confirm

This method will always install the current state of the git. To get a released version head to the [release page](https://github.com/Ikaroon/TMP3D/releases)! Each release post will include the correct url for the release in question. In general you just have to append `#<version>` at the end of the url (e.g. `https://github.com/Ikaroon/TMP3D.git#0.1.1`).

## How to use
To understand how to setup a TextMeshPro for 3D you can check out the sample in the package. For downloading that follow these steps:
1. Open the package manager in Unity from `Window>Package Manager`
2. Select `Text Mesh Pro 3D Support` in the section `Ikaroon`
3. Expand `Samples`
4. Click `Import` next to `Solid Text`
5. Now open the scene from `Assets/Samples/Text Mesh Pro 3D Support/<version>/Solid Text/Scenes/Sample_TMP3D`

If you still need help, here are some steps how you setup a TextMeshPro for 3D.
There are two ways of creating a TextMeshPro 3D.

**The Automatic way:**
  1. Create a TextMeshPro in a scene from `3D Object>Text - TextMeshPro (3D)`
  2. Replace the FontAsset with another font
  4. Click `Create 3D Font Asset Variant` if it's not a 3D font already (The button will be disabled otherwise)
  5. You have now access to 3D text!

**The Manual way:**
  1. Create a new FontAsset by using the `Font Asset Creator` from `Window>Text Mesh Pro>Font Asset Creator`
  2. Expand the created Asset and select the Material
  3. Change the Material's shader to `TextMeshPro/3D/Unlit`
  4. Create a TextMeshPro in a scene from `3D Object>Text - TextMeshPro` **NOT** from `UI>Text - TextMeshPro` this is not supported yet.
  5. Add a TMP3D_Handler component from `Script>Ikaroon.TMP3D>TMP3D_Handler`
  6. Apply the FontAsset to the TextMeshPro component
  7. You have now access to 3D text!