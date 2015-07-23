![](http://vignette3.wikia.nocookie.net/retroconsoles/images/7/74/R.E.A.L_3DO_Interactive_Multiplayer_logo.png/revision/latest?cb=20130607161233)
***
_The Panasonic 3do Real Multiplayer was a Home Video Game Console developed by the 3do company in 1994_

***
## Emulator: [4do-libretro](https://github.com/libretro/4do-libretro)

## es_systems.cfg
```
<system>
    <name>3do</name>
    <fullname>3do</fullname>
    <path>~/.emulationstation/roms/3do</path>
    <extension>.iso .ISO</extension>
    <command>%HOMEPATH%\.emulationstation\systems\retroarch\retroarch.exe -L %HOMEPATH%\.emulationstation\systems\retroarch\cores\4do_libretro.dll "%ROM_RAW%"</command>
    <platform>3do</platform>
    <theme>3do</theme>
  </system>
```

## ROMS
Accepted File Extensions: **.iso**

Place your 3do ROMs in
```
\.emulationstation\roms\3do
```
## BIOS

The file needed is **panafz10.bin**

Place your panafz10.bin BIOS file in
```
\.emulationstation\systems\retroarch\content
```
## Controls

![3dodiagram](https://cloud.githubusercontent.com/assets/10035308/8237801/0ae4d6fc-15af-11e5-803f-8ba408d48362.png)