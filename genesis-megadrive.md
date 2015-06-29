![Sega Genesis](http://upload.wikimedia.org/wikipedia/en/1/12/GenesisLogo.png)![Megadrive](http://upload.wikimedia.org/wikipedia/en/a/a8/Megadrive_logo.png)
***
_This console, known as the Genesis in North America and the Mega Drive everywhere else in the world, was released by Sega in 1998_
***
## Emulators: [libretro-picodrive](https://github.com/libretro/picodrive), [libretro-Genesis-Plus-GX](https://github.com/libretro/Genesis-Plus-GX)
## es_systems.cfg

### Megadrive
```
  <system>
    <name>megadrive</name>
    <fullname>Sega Mega Drive / Genesis</fullname>
    <path>~/.emulationstation/roms/megadrive</path>
    <extension>.smd .bin .gen .md .sg .SMD .BIN .GEN .MD .SG</extension>
    <command>%HOMEPATH%\.emulationstation\systems\retroarch\retroarch.exe -L %HOMEPATH%\.emulationstation\systems\retroarch\cores\genesis_plus_gx_libretro.dll "%ROM_RAW%"</command>
    <platform>megadrive</platform>
    <theme>megadrive</theme>
  </system>
```

### Genesis
```
 <system>
    <name>genesis</name>
    <fullname>Sega Genesis</fullname>
    <path>~/.emulationstation/roms/genesis</path>
    <extension>.smd .bin .gen .md .sg .SMD .BIN .GEN .MD .SG</extension>
    <command>%HOMEPATH%\.emulationstation\systems\retroarch\retroarch.exe -L %HOMEPATH%\.emulationstation\systems\retroarch\cores\genesis_plus_gx_libretro.dll "%ROM_RAW%"</command>
    <platform>genesis</platform>
    <theme>genesis</theme>
  </system>
```

## ROMS
Accepted File Extensions: **.smd .bin .md .iso**

Place your ROMS in either
```
\.emulationstation\roms\megadrive
```
or
```
\.emulationstation\roms\genesis 
```

## Controls


### Configuring a 6-buttons controller

First you need to tell retroarch to use 6 buttons controllers, because the default is to use 3 buttons ones. Launch a megadrive game and go in the retroarch menu (default mapping: `select + x`). Go in `Options -> Core Options` and set the two input devices to `6 button pad`. Then go back to be root of the menu and choose to save the configuration.

### 3 Button Genesis/MegaDrive Controller

![genesis](https://cloud.githubusercontent.com/assets/10035308/7336303/aec335e0-ebb4-11e4-93b3-26037dd26ffb.png)

### 6 Button Genesis/MegaDrive Wireless Controller

![genesis6btn](https://cloud.githubusercontent.com/assets/10035308/7336429/7e524110-ebbb-11e4-8777-05a824384d34.png)

### 6 Button Genesis/MegaDrive ArcadePad Controller

![megadrive6btnarcadepaddiagram](https://cloud.githubusercontent.com/assets/10035308/8268483/8b1b6dae-1744-11e5-9407-df58e2a81aad.png)