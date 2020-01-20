Piety is a mood-like game mech. Your religion describes what is good and what is bad for your pawn and so depends on piety level pawn will be more or less religious. Pawn with high piety would be more affected by sins and virtues (e.g. eating banned food / killing the heretics). High and low piety level has affection on pawn mood too.

Piety level will decrease over time. Piety of pawn not interacted with any religion life will decrease to zero and sometime he should lose his religion.

Piety has 5 levels:
* Very low
* Low
* Satisfied
* High
* Very high


### Modding
``` xml
<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRNeedSettingsBase">
	<defName> YourReligionSettingsDefName </defName>
	<settings Class="ReligionsOfRimworld.ReligionSettings_PietyNeed">
		<pietyNeed>NeedDefName</pietyNeed>
		<needThought>NeedThoughtDefName</needThought>
	</settings>
</ReligionsOfRimworld.ReligionSettingsDef>
```

* **pietyNeed** – defname of your religion need def. 
* **needThought** (optional) – thought that a pawn having depending on piety level 

### Avaliable defs

**pietyNeed**:
* Piety

**needThought**:
* RoR_ThoughtNeedPiety

