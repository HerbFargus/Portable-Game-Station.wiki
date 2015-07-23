![Sega CD Logo](http://img1.wikia.nocookie.net/__cb20120209224111/logopedia/images/d/da/Sega_CD_logo_(USA).png)
***
The Sega CD was yet another add-on to the Sega Genesis. It was released in 1991.

***
## Emulators: [libretro-Genesis-Plus-GX](https://github.com/libretro/Genesis-Plus-GX), [libretro-picodrive](https://github.com/libretro/picodrive)

## es_systems.cfg
```
 <system>
    <name>segacd</name>
    <fullname>Sega Mega Drive / Genesis</fullname>
    <path>~/.emulationstation/roms/segacd</path>
    <extension>.smd .bin .md .zip .iso .SMD .BIN .MD .ZIP .ISO</extension>
    <command>%HOMEPATH%\.emulationstation\systems\retroarch\retroarch.exe -L %HOMEPATH%\.emulationstation\systems\retroarch\cores\picodrive_libretro.dll "%ROM_RAW%"</command>
    <platform>segacd</platform>
    <theme>segacd</theme>
  </system>
```

## ROMS
Accepted File Extensions: **.smd .bin .md .iso**

Place your Sega CD ROMS (.bin AND .cue) in
```
\.emulationstation\roms\segacd
```

If you don't have the corresponding .cue file in the same folder as your .bin file, your game may not have sound.

## BIOS

The BIOS filename is: **us_scd1_9210.bin**

For the Genesis-Plus-GX core you need to rename the US bios above to: **bios_CD_U.bin**

Place this BIOS file in
```
\.emulationstation\systems\retroarch\content
```
BIOS files that may also work are: eu_mcd1_9210.bin, jp_mcd1_9112.bin (Europe and Japan respectively)

## Controls

### 3 Button Genesis/MegaDrive Controller

![genesis](https://cloud.githubusercontent.com/assets/10035308/7336303/aec335e0-ebb4-11e4-93b3-26037dd26ffb.png)

### 6 Button Genesis/MegaDrive Controller

![genesis6btn](https://cloud.githubusercontent.com/assets/10035308/7336429/7e524110-ebbb-11e4-8777-05a824384d34.png)

### 6 Button Genesis/MegaDrive ArcadePad Controller

![megadrive6btnarcadepaddiagram](https://cloud.githubusercontent.com/assets/10035308/8268483/8b1b6dae-1744-11e5-9407-df58e2a81aad.png)