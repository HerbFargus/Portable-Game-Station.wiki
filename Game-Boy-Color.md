![Game Boy Color Logo](http://fc08.deviantart.net/fs70/i/2013/297/c/7/gameboy_color_logo_by_ringostarr39-d6qt2ly.png)
***
_The Game Boy Color was an 8 bit handheld gaming console released by Nintendo in 1998. Pokemon Yellow anyone?_

***

## Emulators: [gambatte-libretro](https://github.com/libretro/gambatte-libretro), [Visual Boy Advance](http://sourceforge.net/projects/vba/), [TGB Dual](http://gigo.retrogames.com/download.html), [BGB](http://bgb.bircd.org/), [gest](http://koti.mbnet.fi/gest_emu/), [higan](http://byuu.org/), [kigb](http://kigb.emuunlim.com/), [playguy](http://www.emulator-zone.com/doc.php/gameboy/playguy.html)

## es_systems.cfg
```
<system>
	<name>gbc</name>
	<fullname>Game Boy Color</fullname>
	<path>~/.emulationstation/roms/gbc</path>
	<extension>.gbc .GBC</extension>
	<command>%HOMEPATH%\.emulationstation\systems\retroarch\retroarch.exe -L %HOMEPATH%\.emulationstation\systems\retroarch\cores\gambatte_libretro.dll "%ROM_RAW%"</command>
	<platform>gbc</platform>
	<theme>gbc</theme>	
  </system>
```

## ROMS

Accepted File Extensions: **.gbc**

Place your Game Boy Color ROMs in
```
\.emulationstation\roms\gbc
```
## Controls

![gameboycolor](https://cloud.githubusercontent.com/assets/10035308/7334404/bd65e496-eb4e-11e4-82e6-78494534d305.png)