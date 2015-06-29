![](http://upload.wikimedia.org/wikipedia/commons/b/b9/Virtual_Boy_Logo.png)
***
_The Virtual Boy was Nintendo's attempt at virtual reality in 1995 and it was a horrid commercial failure._

***
## Emulator: [beetle-vb-libretro](https://github.com/libretro/beetle-vb-libretro)

## es_systems.cfg
```
 <system>
    <name>virtualboy</name>
    <fullname>Virtual Boy</fullname>
    <path>~/.emulationstation/roms/virtualboy</path>
    <extension>.vb .VB</extension>
    <command>%HOMEPATH%\.emulationstation\systems\retroarch\retroarch.exe -L %HOMEPATH%\.emulationstation\systems\retroarch\cores\mednafen_vb_libretro.dll "%ROM_RAW%"</command>
    <platform>virtualboy</platform>
    <theme>virtualboy</theme>
  </system>
```

## ROMS
Accepted File Extension: **.vb**

Place your Virtual Boy ROMs in 
```
\.emulationstation\roms\virtualboy
```

## Controls

![virtualboydiagram](https://cloud.githubusercontent.com/assets/10035308/8246349/6552ef7a-15fa-11e5-9a78-1800b51cccc5.png)