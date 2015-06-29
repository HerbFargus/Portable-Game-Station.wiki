![Nintendo 64 Logo](http://images2.wikia.nocookie.net/__cb20130424181606/theamazingworldofgumball/images/3/38/Nintendo_64_Logo.png)
***
_The Nintendo 64 is a 5th generation gaming console released by Nintendo in 1996_

***

## Emulators: [Mupen64plus-libretro](https://github.com/libretro/mupen64plus-libretro), [Mupen64plus](https://code.google.com/p/mupen64plus/)

## es_systems.cfg
```
<system>
	<name>n64</name>
	<fullname>Nintendo 64</fullname>
	<path>~/.emulationstation/roms/n64</path>
	<extension>.v64 .z64 .n64 .V64 .Z64 .N64</extension>
	<command>%HOMEPATH%\.emulationstation\systems\retroarch\retroarch.exe -L %HOMEPATH%\.emulationstation\systems\retroarch\cores\mupen64plus_libretro.dll "%ROM_RAW%"</command>
	<platform>n64</platform>
	<theme>n64</theme>	
  </system>
```

## ROMS
Accepted File Extensions: **.z64 .n64 .v64**

Place your Nintendo 64 ROMs in 
```
\.emulationstation\roms\n64
```
## Controls

![nintendo_n64_diagram](https://cloud.githubusercontent.com/assets/10035308/7334793/6b406d8c-eb5b-11e4-8474-56a340521e71.png)
