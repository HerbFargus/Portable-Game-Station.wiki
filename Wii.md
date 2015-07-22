![Wii](http://vignette4.wikia.nocookie.net/zelda/images/0/0f/Wii_(logo).png/revision/latest?cb=20091009014927)

***
_The Nintendo Wii is a home video game system that was released by Nintendo in 2006._

***
## Emulator: [Dolphin](https://dolphin-emu.org/)

## es_systems.cfg
```
<system>
	<name>wii</name>
	<fullname>Nintendo Wii</fullname>
	<path>~/.emulationstation/roms/wii</path>
	<extension>.iso .ISO</extension>
	<command>"%HOMEPATH%\.emulationstation\systems\dolphin\dolphin.exe" -e "%ROM_RAW%"</command>
	<platform>wii</platform>
	<theme>wii</theme>	
  </system>
```
## ROMS

Accepted File Extensions: **.iso**

Place your Wii ROMs in 
```
\.emulationstation\roms\wii
```