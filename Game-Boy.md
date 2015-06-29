![Game Boy Logo](http://vignette3.wikia.nocookie.net/fantendo/images/d/df/Game_Boy_logo-1-.png/revision/latest?cb=20120610211616)
***
_The Game Boy was released by Nintendo in 1989 thus kicking off the era of handheld gaming and Pokemon._
***
## Emulators: [gambatte-libretro](https://github.com/libretro/gambatte-libretro), [Visual Boy Advance](http://sourceforge.net/projects/vba/), [TGB Dual](http://gigo.retrogames.com/download.html), [BGB](http://bgb.bircd.org/), [gest](http://koti.mbnet.fi/gest_emu/), [higan](http://byuu.org/), [kigb](http://kigb.emuunlim.com/), [playguy](http://www.emulator-zone.com/doc.php/gameboy/playguy.html)

## es_systems.cfg

```
 <system>
    <name>gb</name>
    <fullname>Game Boy</fullname>
    <path>~/.emulationstation/roms/gb</path>
    <extension>.gb .GB</extension>
    <command>%HOMEPATH%\.emulationstation\systems\retroarch\retroarch.exe -L %HOMEPATH%\.emulationstation\systems\retroarch\cores\gambatte_libretro.dll "%ROM_RAW%"</command>
    <platform>gb</platform>
    <theme>gb</theme>
  </system>
```

## ROMS

Accepted File Extensions: **.gb**

Place your Game Boy ROMs in
```
\.emulationstation\roms\gb
```
## Controls

![gameboy](https://cloud.githubusercontent.com/assets/10035308/7334402/bd640072-eb4e-11e4-8251-d2bc3b876153.png)

## Advanced Configurations
### How to Colourise Game Boy games

Open RGUI by pressing select+x or on the keyboard pressing your hotkey+F1 then navigate to options

-Select Core Options

-Change GB Colorization from disabled to enabled (by pressing the right button on your keyboard)

-Then restart the game by selecting load content (history) and choose your game now in colour!