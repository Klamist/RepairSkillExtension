# SPT - Repair Skill Extension

A SPT 5.0 Server Mod for:

Allowing repair skill (Light / Heavy Armor) on FaceCover & Visor, gaining exp and add buff.

## Installation

Extract `RepairSkillExtension.zip` into your SPT folder (the one with `EscapeFromTarkov.exe`).

## Building

`dotnet build -c Release` packs `RepairSkillExtension.zip` next to the project.
Add `-p:DeployToGame=true` to also copy the mod into the SPT folder, and `-p:TarkovDir="D:\SPT"` if yours isn't at `..\..\SPT 5`. An installed `buffs.jsonc` is never overwritten.
