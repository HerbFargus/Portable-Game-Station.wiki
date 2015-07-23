![Atari 5200](http://client-cdn.crystalcommerce.com/photo/pinkgorillagames/file/64518/large/atari-5200-logo.jpg?1377816190)
***
_Atari released a series of 8 bit computers (400, 800, 1200XL, 600XL, 800XL, 130XE, XEGS) and a video game console known as the Atari 5200 from 1979 to 1992_
***
## Emulator: [Atari800](http://atari800.sourceforge.net/) 
This emulator emulates the Atari 8 bit family: 400, 800, 1200XL, 600XL, 800XL, 130XE, XEGS and the Atari 5200. This one of the more tricky emulators to get set up as it requires a multiplicity of BIOS files and configurations depending on what systems you want to utilise but it seems to run Atari 5200 games pretty well.

## es_systems.cfg
```
   <system>
    <name>atari5200</name>
    <fullname>Atari 5200</fullname>
    <path>~/.emulationstation/roms/atari5200</path>
    <extension>.a52 .bin .A52 .BIN</extension>
    <command>%HOMEPATH%\.emulationstation\systems\retroarch\retroarch.exe -L %HOMEPATH%\.emulationstation\systems\retroarch\cores\hatari_libretro.dll "%ROM_RAW%"</command>
    <platform>atari5200</platform>
    <theme>atari5200</theme>
  </system>
  
    <system>
    <name>atari800</name>
    <fullname>Atari 800</fullname>
    <path>~/.emulationstation/roms/atari800</path>
    <extension>.bas .xex .atr .xfd .dcm .atr.gz .xfd.gz .BAS .XEX .ATR .XFD .DCM .ATR.GZ .XFD.GZ</extension>
    <command>%HOMEPATH%\.emulationstation\systems\retroarch\retroarch.exe -L %HOMEPATH%\.emulationstation\systems\retroarch\cores\hatari_libretro.dll "%ROM_RAW%"</command>
    <platform>atari800</platform> 
    <theme>atari800</theme>
  </system>
```
## ROMS
Accepted File Extensions: **.xex .bin .a52**

Place your Atari 400,800,5200 ROMS in
```shell
/home/pi/RetroPie/roms/atari800
```
## BIOS
There are 5 main BIOS needed for the Atari800 emulator:

**ATARIXL.ROM** (BIOS for Atari XL/XE OS)

**ATARIBAS.ROM** (BIOS for the BASIC interpreter)

**ATARIOSA.ROM** (BIOS for Atari 400/800 PAL)

**ATARIOSB.ROM** (BIOS for Atari 400/800 NTSC)

**5200.rom** (BIOS for the Atari 5200)

Place these files in
```shell
\.emulationstation\systems\retroarch\content
```
