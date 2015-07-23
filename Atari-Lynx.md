![Atari Lynx](http://www.foregames.nl/uploaded_images/Lynx_Logo.jpg)
***
_The Atari Lynx is the world's first handheld gaming console with a color screen. It was released by Atari in 1989_
***
## Emulators: [libretro-handy](https://github.com/libretro/libretro-handy), [Handy](http://handy.sourceforge.net/)

## es_systems.cfg
```
<system>
    <name>atarilynx</name>
    <fullname>Atari Lynx</fullname>
    <path>~/.emulationstation/roms/atarilynx</path>
    <extension>.lnx .LNX</extension>
    <command>%HOMEPATH%\.emulationstation\systems\retroarch\retroarch.exe -L %HOMEPATH%\.emulationstation\systems\retroarch\cores\handy_libretro.dll "%ROM_RAW%"</command>
    <platform>atarilynx</platform>
    <theme>atarilynx</theme>
  </system>
```
## ROMS
Accepted File Extensions: **.lnx**

Place your Lynx ROMS in:
```shell
.emulationstation\roms\atarilynx
```

## BIOS

The BIOS file necessary is called: **lynxboot.img** 

Place your the lynxboot.img file in 
```
\.emulationstation\systems\retroarch\content
```
## Controls

![atari_lynx](https://cloud.githubusercontent.com/assets/10035308/8176465/8d4a4c74-13b8-11e5-9956-c059ac3fc9e1.png)