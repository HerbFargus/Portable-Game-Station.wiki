![TurboGrafx Logo](http://www.videogameobsession.com/videogame/tg16/logo-TG16-vgo.jpg)
***
_The TurboGrafx-16 Entertainment SuperSystem, originally known in Japan as the PC Engine, is a home video game console joint-developed by Hudson Soft and NEC, released in 1987._
***
## Emulator: [lr-mednafen-pce-fast](https://github.com/libretro/beetle-pce-fast-libretro) [lr-Mednafen_SGX](https://github.com/libretro/beetle-supergrafx-libretro)

## es_systems.cfg
```
  <system>
    <name>pcengine</name>
    <fullname>TurboGrafx 16 (PC Engine)</fullname>
    <path>~\.emulationstation\roms\pcengine</path>
    <extension>.pce .zip .cue .PCE .ZIP .CUE</extension>
    <command>%HOMEPATH%\.emulationstation\systems\retroarch\retroarch.exe -L %HOMEPATH%\.emulationstation\systems\retroarch\cores\mednafen_pce_fast_libretro.dll "%ROM_RAW%"</command>
    <platform>pcengine</platform>
    <theme>pcengine</theme>
  </system>
```

## ROMS
Accepted File Extensions: **.pce**

Place your PC Engine/ TurboGrafx-16 ROMs in
```
\.emulationstation\roms\pcengine
```

## BIOS

The BIOS file necessary is called: **syscard3.pce** 

Place your the syscard3.pce file in 
```
\.emulationstation\systems\retroarch\content
```
Note: The 'SYSCARD3.PCE' needs to be placed in with the ROM files to play Turbo CD games.

## Controls

![turbografx16diagram](https://cloud.githubusercontent.com/assets/10035308/8239221/aa5f3602-15b7-11e5-9c9f-54322c0a18bc.png)