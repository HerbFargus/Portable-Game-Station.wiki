![Master System Logo](http://selmiak.bplaced.net/games/sms/sms/sms.png)

***
_The Sega Master System was a 4th generation video game console released by Sega in 1987._
***
## Emulators: [Osmose](https://github.com/RetroPie/osmose-rpi), [libretro-Genesis-Plus-GX](https://github.com/libretro/Genesis-Plus-GX), [libretro-picodrive](https://github.com/libretro/picodrive)

## es_systems.cfg
```
<system>
    <name>mastersystem</name>
    <fullname>Sega Master System</fullname>
    <path>~/.emulationstation/roms/mastersystem</path>
    <extension>.sms .bin .SMS .BIN</extension>
    <command>%HOMEPATH%\.emulationstation\systems\retroarch\retroarch.exe -L %HOMEPATH%\.emulationstation\systems\retroarch\cores\genesis_plus_gx_libretro.dll "%ROM_RAW%"</command>
    <platform>mastersystem</platform>
    <theme>mastersystem</theme>
  </system>
```
## ROMS

Accepted File Extensions: **.sms**

Place your Master System ROMs in
```
\.emulationstation\roms\mastersystem
```
## Controls

![mastersystem](https://cloud.githubusercontent.com/assets/10035308/7334954/59794038-eb60-11e4-989d-6367c1fda8ef.png) 