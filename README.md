# Calm Clouds

By RetchERezzed\*

Calm Clouds: slower clouds for Nivalis Nights, in three speeds

**[Download v1.0](https://github.com/RetchERez/Nivalis-Calm-Clouds/releases/latest)** · [Nexus Mods page](https://www.nexusmods.com/nivalisnights/mods/31) · [Legal notice](LEGAL.md)

![Calm Clouds](images/screenshot-1.jpg)

You need your own copy of Nivalis Nights. The game is not included.

---

## CalmClouds v1.0

## ABOUT

Love the city, but find the fast-moving sky distracting? Calm Clouds slows the cloud animation in Nivalis Nights to a gentler pace. Choose how slowly you want the clouds to move, install your preferred version, and enjoy the view.

## CORE FEATURES

✓ Slower cloud movement and flowing cloud animation

✓ Three ready-to-install speed options

✓ Applies automatically while playing

✓ No menu or hotkey required

✓ Adjustable speed through the included configuration file

## CHOOSE YOUR SPEED

**50% Speed** | Clouds move at half their normal speed

**25% Speed** | Clouds move at one-quarter of their normal speed

**10% Speed** | Clouds move at one-tenth of their normal speed

These percentages describe the remaining animation speed. Lower values mean slower clouds.

**Install ONE version.** Each package includes the same plugin with its own speed configuration.

## REQUIREMENTS

✓ Nivalis Nights for Windows / Steam

✓ BepInEx 6 Unity IL2CPP Windows x64

✕ BepInEx 5, Unity Mono builds and x86 builds are not supported

## INSTALLATION

**1)** Fully close Nivalis Nights

**2)** Install the required BepInEx loader if needed

**3)** Download and extract your chosen 50%, 25% or 10% package

**4)** Copy the included BepInEx folder into the game's root directory, beside Nivalis Nights.exe

**5)** Merge folders and replace the CalmClouds DLL and configuration when prompted

**6)** Restart the game

**Copy BOTH the plugin and configuration.** The configuration selects your package's speed. Without it, the plugin defaults to 10%.

## SWITCHING SPEEDS

Close the game and install your preferred package over the current version. Replace both the DLL and configuration, then restart. Keep exactly one installed CalmClouds DLL.

## CUSTOM SPEED

Open:

BepInEx\config\com.retch.nivalis.calmclouds.cfg

Under **[Clouds]**, change:

SpeedMultiplier = 0.1

**0.5** | 50% speed

**0.25** | 25% speed

**0.1** | 10% speed

**0** | Freeze cloud animation

**1** | Normal speed

Edit while the game is closed, save the file, and restart.

## TROUBLESHOOTING

**Clouds still moving quickly //** Confirm you copied the included configuration, check its SpeedMultiplier value, and restart the game

**Wrong speed after switching packages //** Replace the old configuration with the one from your chosen package

**Plugin does not load //** Check the BepInEx version and BepInEx\LogOutput.log

## UNINSTALLATION

**1)** Close the game

**2)** Remove BepInEx\plugins\NivalisCalmClouds

**3)** Restart the game

## CHANGELOG

**v1.0.0**

✓ Initial release

✓ Added 50%, 25% and 10% cloud-speed packages

✓ Added configurable cloud animation speed

\*AI-Directed by Retch
