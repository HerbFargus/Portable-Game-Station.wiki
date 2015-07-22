![PC-FX](https://s-media-cache-ak0.pinimg.com/736x/30/8a/ba/308aba81d445f0fd2fb18c27de1d067f.jpg)

***
_The PC-FX was a home video game console released only in Japan in 1994 by NEC. It was their last console._

***

## Emulator: [Mednafen pcfx](https://github.com/libretro/beetle-pcfx-libretro)

## es_systems.cfg
```
<system>
    <name>pcfx</name>
    <fullname>PC-FX</fullname>
    <path>~/.emulationstation/roms/pcfx</path>
    <extension>.iso .ISO .bin .BIN</extension>
    <command>%HOMEPATH%\.emulationstation\systems\retroarch\retroarch.exe -L %HOMEPATH%\.emulationstation\systems\retroarch\cores\mednafen_pcfx_libretro.dll "%ROM_RAW%"</command>
    <platform>pcfx</platform>
    <theme>pcfx</theme>
</system>
```
## ROMS
Accepted File Extensions: **.iso .bin**

Place your PC-FX roms in 
```
\.emulationstation\roms\pcfx
```