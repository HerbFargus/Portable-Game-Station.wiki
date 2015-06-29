![Nintendo Entertainment System Logo](http://upload.wikimedia.org/wikipedia/commons/thumb/0/0d/NES_logo.svg/640px-NES_logo.svg.png)
***
_The Nintendo Entertainment System (NES) is an 8-bit home video game console that was released by Nintendo in 1985._

***
## Emulators: [lr-nestopia](https://github.com/libretro/nestopia), [lr-fceumm](https://github.com/libretro/libretro-fceumm), [lr-quicknes](https://github.com/libretro/QuickNES_Core)

## es_systems.cfg
```
<system>
	<name>nes</name>
	<fullname>Nintendo Entertainment System</fullname>
	<path>~/.emulationstation/roms/nes</path>
	<extension>.nes .NES</extension>
	<command>%HOMEPATH%\.emulationstation\systems\retroarch\retroarch.exe -L %HOMEPATH%\.emulationstation\systems\retroarch\cores\nestopia_libretro.dll "%ROM_RAW%"</command>
	<platform>nes</platform>
	<theme>nes</theme>	
  </system>
```

## ROMS

Accepted File Extensions: **.zip .nes .smc .sfc .fig .swc .mgd**

Place your NES Roms in
```
\.emulationstation\roms\nes
```

## Controls

![nesdiagram](https://cloud.githubusercontent.com/assets/10035308/8245062/4f0c5b8e-15e6-11e5-9255-b920543518d6.png)