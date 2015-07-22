![SNES Logo](http://s20.postimg.org/nski1953x/sneslogo.jpg)
***
_The Super Nintendo Entertainment System (or SNES) was a 4th generation video game console released by Nintendo in 1991. It is one of the most popular consoles._
***

## Emulators: [libretro-snes9x-next](https://github.com/libretro/snes9x-next), [PiSNES](https://github.com/RetroPie/pisnes), [snes9x-rpi](https://github.com/RetroPie/snes9x-rpi), [libretro-armsnes](https://github.com/rmaz/ARMSNES-libretro), [libretro-catsfc](https://github.com/libretro/CATSFC-libretro), [libretro-pocketsnes](https://github.com/libretro/pocketsnes-libretro)

for Retroarch 1.22 use Snes9x.

## es_systems.cfg
```
 <system>
	<name>snes</name>
	<fullname>Super Nintendo Entertainment System</fullname>
	<path>~/.emulationstation/roms/snes</path>
	<extension>.smc .sfc .SMC .SFC</extension>
	<command>%HOMEPATH%\.emulationstation\systems\retroarch\retroarch.exe -L %HOMEPATH%\.emulationstation\systems\retroarch\cores\snes9x_libretro.dll "%ROM_RAW%"</command>
	<platform>snes</platform>
	<theme>snes</theme>	
  </system>
```

## ROMS

Accepted File Extensions: **.zip .smc .sfc .fig .swc**

Place your SNES ROMs in
```
/home/pi/RetroPie/roms/snes
```

## Controls

![snes](https://cloud.githubusercontent.com/assets/10035308/7334403/bd655d6e-eb4e-11e4-8fd7-a4424aad1034.png)