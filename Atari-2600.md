![Atari 2600](http://upload.wikimedia.org/wikipedia/commons/0/09/Atari_2600_Logo.png)
***
_The Atari 2600 was a home video game console released by Atari in 1977_
***
## Emulators: [Stella](http://stella.sourceforge.net/), [stella-libretro](https://github.com/libretro/stella-libretro), [z26](http://www.whimsey.com/z26/z26.html)

## es_systems.cfg

```
<system>
    <name>atari2600</name>
    <fullname>Atari 2600</fullname>
    <path>~/.emulationstation/roms/atari2600</path>
    <extension>.a26 .bin .rom .A26 .BIN .ROM</extension>
    <command>%HOMEPATH%\.emulationstation\systems\retroarch\retroarch.exe -L %HOMEPATH%\.emulationstation\systems\retroarch\cores\stella_libretro.dll "%ROM_RAW%"</command>
    <platform>atari2600</platform>
    <theme>atari2600</theme>
</system>
```

## ROMS
Accepted File Extensions: **.bin .a26 .rom**

Place your Atari 2600 ROMS in
```shell
.emulationstation\roms\atari2600
```
## Controls
You will configure controls differently depending on which emulator you use:

### Stella-Libretro

![atari2600diagram](https://cloud.githubusercontent.com/assets/10035308/8237960/02aa13fc-15b0-11e5-92c2-311e8960883b.png)

### Stella

Default Controls:
```shell
P0 Joystick Up: Up, J0/A1/-
P0 Joystick Down: Down, J0/A1/+
P0 Joystick Left: Left, J0/A0/-
P0 Joystick Right: Right, J0/A0/+
P0 Joystick Fire: Space, Lctrl, J0/B0
P0 Booster Top Trigger: 4
P0 Booster Handle Grip: 5

Configuration Menu: TAB

Press Tab to access configuration menu- choose input settings and under the tab Emul. Events you can create custom controller mappings to work for your individual controllers
```