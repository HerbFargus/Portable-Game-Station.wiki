![](http://atariage.com/forums/uploads/monthly_09_2013/post-2754-0-29015300-1378838194.jpg)

***
_The Atari Jaguar was the first 64 bit video game console released in 1993. It was a bad enough commercial failure that it put Atari out of the home video game console business._

***

## Emulator: [virtualjaguar-libretro](https://github.com/libretro/virtualjaguar-libretro) (Experimental)

## es_systems.cfg

```
 <system>
    <name>atarijaguar</name>
    <fullname>Atari Jaguar</fullname>
    <path>~/.emulationstation/roms/atarijaguar</path>
    <extension>.j64 .J64 .jag .JAG</extension>
    <command>%HOMEPATH%\.emulationstation\systems\retroarch\retroarch.exe -L %HOMEPATH%\.emulationstation\systems\retroarch\cores\virtualjaguar_libretro.dll "%ROM_RAW%"</command>
    <platform>atarijaguar</platform>
    <theme>atarijaguar</theme>
  </system>
```

## ROMS

Accepted File Extensions: **.j64 .jag**

Place your Atari Jaguar ROMs in 
```
\.emulationstation\roms\atarijaguar
```
## Controls

![atarijaguardiagram](https://cloud.githubusercontent.com/assets/10035308/8268598/4a5d1868-1748-11e5-994d-e0d508d8877b.png)