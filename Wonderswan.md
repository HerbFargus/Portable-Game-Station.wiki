![](http://img2.wikia.nocookie.net/__cb20140801212200/logopedia/images/f/f1/Bandai_WonderSwan_Logo_1.png)

***

WonderSwan is a handheld gaming device that was released by Bandai solely in Japan in 1991. 
***

## Emulator: [Libretro-mednafen-wswan](https://github.com/libretro/beetle-wswan-libretro.git)

## es_systems.cfg
```
 <system>
    <name>wonderswan</name>
    <fullname>Wonderswan</fullname>
    <path>~/.emulationstation/roms/wonderswan</path>
    <extension>.ws .wsc</extension>
    <command>%HOMEPATH%\.emulationstation\systems\retroarch\retroarch.exe -L %HOMEPATH%\.emulationstation\systems\retroarch\cores\mednafen_wswan_libretro.dll "%ROM_RAW%"</command>
    <platform>wonderswan</platform>
    <theme>wonderswan</theme>
  </system>
```

## ROMS

Accepted File Extensions **.ws .wsc**

Place your WonderSwan ROMs in
```
\.emulationstation\roms\wonderswan
```

## Controls
