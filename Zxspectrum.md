![ZX Spectrum Logo](http://vignette1.wikia.nocookie.net/vsrecommendedgames/images/a/a5/ZX_Spectrum_Logo.png/revision/latest/scale-to-width/640?cb=20150109101859)

***
_The ZX Spectrum was an 8 bit series of home computers released by Sinclair Research in 1982._

***

## Emulators: [libretro-fuse](https://github.com/libretro/fuse-libretro), [FBZX](http://www.rastersoft.com/fbzx.html), [Fuse](http://fuse-emulator.sourceforge.net/)

## es_systems.cfg
```
  <system>
    <name>zxspectrum</name>
    <fullname>ZX Spectrum</fullname>
    <path>~/.emulationstation/roms/zxspectrum</path>
    <extension>sna .szx .z80 .tap .tzx .gz .udi .mgt .img .trd .scl .dsk SNA .SZX .Z80 .TAP .TZX .GZ .UDI .MGT .IMG .TRD .SCL .DSK</extension>
    <command>%HOMEPATH%\.emulationstation\systems\retroarch\retroarch.exe -L %HOMEPATH%\.emulationstation\systems\retroarch\cores\fuse_libretro.dll "%ROM_RAW%"</command>
    <platform>zxspectrum</platform>
    <theme>zxspectrum</theme>
  </system>
```
## ROMS

Accepted File Extensions: **sna .szx .z80 .tap .tzx .gz .udi .mgt .img .trd .scl .dsk**

Place your ZX Spectrum ROMs in
```
\.emulationstation\roms\zxspectrum
```
## Controls

Controls are a bit finicky. Press select to open an on screen keyboard
