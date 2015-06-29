![](http://upload.wikimedia.org/wikipedia/commons/4/43/Nintendo_DS_logo.png)

***
The Nintendo DS is a handheld video game console that was released by Nintendo in 2004. The DS stands for Dual Screen.
***

## Emulator: [libretro-desmume](https://github.com/libretro/desmume)

## es_systems.cfg
```
<system>
	<name>nds</name>
	<fullname>Nintendo DS</fullname>
	<path>~/.emulationstation/roms/nds</path>
	<extension>.nds .NDS</extension>
	<command>%HOMEPATH%\.emulationstation\systems\retroarch\retroarch.exe -L %HOMEPATH%\.emulationstation\systems\retroarch\cores\desmume_libretro-future.dll "%ROM_RAW%"</command>
	<platform>nds</platform>
	<theme>nds</theme>	
  </system>
```

## ROMS
Accepted File Extensions: **.nds .bin**

Place your DS ROMs in 
```
\.emulationstation\roms\nds
```

## Controls

![dsdiagram](https://cloud.githubusercontent.com/assets/10035308/8240819/99893d9a-15c2-11e5-9d52-c86db39493f6.png)