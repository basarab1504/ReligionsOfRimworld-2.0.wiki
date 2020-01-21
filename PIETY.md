Piety is a mood-like game mechanic. Your religion describes what is good and what is bad for your pawn and so depending on piety level, the pawn will be more or less religious. A pawn with high piety would be more affected by sins and virtues (e.g. eating banned food / killing the heretics) than a pawn with low piety. High and low piety level has an effect on pawn mood, too.

Piety level will decrease over time. The piety of a pawn not interacting with any religion will decrease to zero, and sometimes cause them to leave the religion.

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

