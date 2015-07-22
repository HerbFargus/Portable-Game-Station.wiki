![Sega 32X Logo](http://emumovies.com/logos/Sega%2032X.png)
***
_The Sega 32X was released as an add-on for the Sega Genesis in 1994. There was a whopping total of 40 games for this console- it was considered a commercial failure._

***
## Emulator: [libretro-picodrive](https://github.com/libretro/picodrive)

## es_systems.cfg
```
<system>
	<name>sega32x</name>
	<fullname>Sega 32x</fullname>
	<path>~/.emulationstation/roms/sega32x</path>
	<extension>.32x .smd .bin .md .32X .SMD .BIN .MD</extension>
	<command>%HOMEPATH%\.emulationstation\systems\retroarch\retroarch.exe -L %HOMEPATH%\.emulationstation\systems\retroarch\cores\picodrive_libretro.dll "%ROM_RAW%"</command>
	<platform>sega32x</platform>
	<theme>sega32x</theme>	
  </system>
```

## ROMS

Accepted File Extensions: **.32x .smd .bin .md**

Place your Sega 32X ROMs in
```
\.emulationstation\roms\sega32x
```
## Controls

### 3 Button Genesis/MegaDrive Controller

![genesis](https://cloud.githubusercontent.com/assets/10035308/7336303/aec335e0-ebb4-11e4-93b3-26037dd26ffb.png)

### 6 Button Genesis/MegaDrive Controller

![genesis6btn](https://cloud.githubusercontent.com/assets/10035308/7336429/7e524110-ebbb-11e4-8777-05a824384d34.png)

### 6 Button Genesis/MegaDrive ArcadePad Controller

![megadrive6btnarcadepaddiagram](https://cloud.githubusercontent.com/assets/10035308/8268483/8b1b6dae-1744-11e5-9407-df58e2a81aad.png)