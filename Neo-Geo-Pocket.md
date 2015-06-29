![](http://thenerdpad.com/wp-content/uploads/2015/04/NEO-GEO-LOGO.gif)

***
The Neo Geo Pocket was a handheld video game system released by SNK in 1998.

***

## Emulator: [Libretro-mednafen-ngp](https://github.com/libretro/beetle-ngp-libretro.git)

## es_systems.cfg
```
 <system>
	<name>ngp</name>
	<fullname>Neo Geo Pocket</fullname>
	<path>~/.emulationstation/roms/ngp</path>
	<extension>.ngp .ngc</extension>
	<command>%HOMEPATH%\.emulationstation\systems\retroarch\retroarch.exe -L %HOMEPATH%\.emulationstation\systems\retroarch\cores\mednafen_ngp_libretro.dll "%ROM_RAW%"</command>
	<platform>ngp</platform>
	<theme>ngp</theme>	
  </system>
```

## ROMS
Accept File Extensions: **.ngp .ngc**

Place your Neo Geo Pocket ROMs in
```
\.emulationstation\roms\ngp
```
## Controls

![neogeopocketdiagram](https://cloud.githubusercontent.com/assets/10035308/8244887/0e06c54a-15e4-11e5-8f8f-28758d16c446.png)