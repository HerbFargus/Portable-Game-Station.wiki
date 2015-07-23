![Sega Saturn](http://fc08.deviantart.net/fs70/f/2012/230/3/e/sega_saturn_logo__vector__by_xmaster555-d5blkb5.png)
***
_The Sega Saturn is a 32 bit 5th generation home video game console released by Sega in 1994. It has a total of 8 processor which makes it one of the more difficult consoles to emulate._
***
## Emulator: [lr-Yabause](https://github.com/libretro/yabause)

## es_systems.cfg
```
  <system>
    <name>saturn</name>
    <fullname>Sega Saturn</fullname>
    <path>~/.emulationstation/roms/saturn</path>
    <extension>.iso .ISO</extension>
    <command>%HOMEPATH%\.emulationstation\systems\retroarch\retroarch.exe -L %HOMEPATH%\.emulationstation\systems\retroarch\cores\yabause_libretro.dll "%ROM_RAW%"</command>
    <platform>saturn</platform>
    <theme>saturn</theme>
  </system>
```

## ROMS

Accepted File Extensions: **.bin .iso .mdf**

Place your Sega Saturn ROMs in 
```
.emulationstation\roms\saturn
```

## BIOS

The BIOS file needed is **saturn_bios.bin**

Place your BIOS in
```
\.emulationstation\systems\retroarch\content
```

## Controls

![saturn](https://cloud.githubusercontent.com/assets/10035308/7449063/327bfb76-f1e9-11e4-9c58-4b38a3c1284d.png)