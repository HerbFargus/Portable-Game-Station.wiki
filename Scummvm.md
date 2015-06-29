![ScummVM Logo](http://upload.wikimedia.org/wikipedia/commons/thumb/b/b1/Scummvm_logo.svg/640px-Scummvm_logo.svg.png)
***
_ScummVM stands for Script Creation Utility for Maniac Mansion (VM stands for virtual machine). ScummVM is a program which allows you to run certain classic graphical point-and-click adventure games, provided you already have their data files_
***
## Emulator: [ScummVM](http://scummvm.org/)

## es_systems.cfg
```
  <system>
    <name>scummvm</name>
    <fullname>ScummVM</fullname>
    <path>~/.emulationstation/roms/scummvm</path>
    <extension>.bat .BAT</extension>
    <command>"%ROM_RAW%"</command>
    <platform>pc</platform>
    <theme>scummvm</theme>
  </system>
```

## ROMS
Accepted File Extensions: This is a tricky question as ScummVM has it's own particular filesets and method of loading- but when all is said and done **.bat** are the filetypes EmulationStation will read.

ScummVM is much different than most romsets in that there are a set of files for each game. 

See the list here: http://wiki.scummvm.org/index.php/Datafiles

Place Your folders of game files in
```
\.emulationstation\roms\scummvm
```

**Quick Start**

-After you've added you files into the scummvm rom folder, open up the +LAUNCH GUI

-then hold down shift and click mass add

-Navigate to the scummvm folder and select it to add all of your files

**Creating Batch Scripts**

open notepad ++
so for example if we had backyard baseball, the gamefiles are named baseball
```
%HOMEPATH%\.emulationstation\systems\scummvm\scummvm.exe -f "BASEBALL"
```
save as baseball.bat and place it in the roms folder

do the same thing for every game file and you will be able to open the game directly from emulationstation rather than going into the scummvm gui first.
