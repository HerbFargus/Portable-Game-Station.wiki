![Gameboy Advance Logo](http://upload.wikimedia.org/wikipedia/commons/thumb/8/8a/Gameboy_advance_logo.svg/640px-Gameboy_advance_logo.svg.png)
***
_The Game Boy Advance is a 32 bit handheld video game console released by Nintendo in 2001._

***
## Emulators: [libretro-gpSP](https://github.com/libretro/gpsp), [libretro-vba-next](https://github.com/libretro/vba-next), [libretro-mgba](https://github.com/libretro/mgba), [Visual Boy Advance](http://sourceforge.net/projects/vba/), [no$gba](http://www.nogba.com/), [higan](http://byuu.org/)

## es_systems.cfg
```
<system>
	<name>gba</name>
	<fullname>Game Boy Advance</fullname>
	<path>~/.emulationstation/roms/gba</path>
	<extension>.gba .GBA</extension>
	<command>%HOMEPATH%\.emulationstation\systems\retroarch\retroarch.exe -L %HOMEPATH%\.emulationstation\systems\retroarch\cores\vba_next_libretro.dll "%ROM_RAW%"</command>
	<platform>gba</platform>
	<theme>gba</theme>
</system>
```

## ROMS
Accepted File Extensions: **.gba**

Place your Game Boy Advance ROMS in 
```
\.emulationstation\roms\gba
```

## BIOS
The Game Boy Advance requires a BIOS called **gba_bios.bin**

Place the BIOS in
```
\.emulationstation\systems\retroarch\bios
```

## Controls

![gameboyadvance](https://cloud.githubusercontent.com/assets/10035308/7334407/bd688f52-eb4e-11e4-8899-246bad0ad139.png)