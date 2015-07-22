![Vectrex](http://standalonepost.com/sites/all/pictures/Nikopik/Vectrex_logo.png)
***
_The Vectrex is a vector display-based home video game console released in 1982_
***

## es_systems.cfg
```
<system>
    <name>vectrex</name>
    <fullname>Vectrex</fullname>
    <path>~/.emulationstation/roms/vectrex</path>
    <extension>.vec .gam .bin .VEC .GAM .BIN</extension>
    <command>%HOMEPATH%\.emulationstation\systems\retroarch\retroarch.exe -L %HOMEPATH%\.emulationstation\systems\retroarch\cores\vecx_libretro.dll "%ROM_RAW%"</command>
    <platform>vectrex</platform>
    <theme>vectrex</theme>
  </system>
```

## Emulator: [libretro-vecx](https://github.com/libretro/libretro-vecx)

## ROMS

Accepted File Extensions: **.vec .gam .bin**

Place your Vectrex ROMs in 
```
\.emulationstation\roms\vectrex
```

## Controls

![vectrex](https://cloud.githubusercontent.com/assets/10035308/8196876/168671c6-144e-11e5-8139-d2d980a936fa.png)