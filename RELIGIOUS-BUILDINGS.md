There are two types of buildings: Main buildings and Facilities.

Main buildings defines a place where your pawns pray. Facilities are used for some certain activities. The Main rule is that Facilities are connected to Main buildings.

### Modding

Main building XML file contains:
``` xml
<ThingDef ParentName=" BaseHolyBuilding ">
  <thingClass>ReligionsOfRimworld.Building_ReligiousBuildingMain</thingClass>
…other code…
</ThingDef>
```

Facility XML:
```xml
<ThingDef ParentName=" BaseHolyBuilding ">
   <thingClass>ReligionsOfRimworld.Building_ReligiousBuildingFacility</thingClass>
</ThingDef>	
```

Put defName of building in an appropriate setting:
```xml
<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRAllowedBuildingsSettingsBase">
	<defName>YourReligionSettingsDefName</defName>
	<settings Class="ReligionsOfRimworld.ReligionSettings_AllowedBuildings">	
		<allowedBuildings>
			…buildings…
		</allowedBuildings>	
	</settings>
</ReligionsOfRimworld.ReligionSettingsDef>
```

### Avaliable defs

**Main**
* Totem

**Facilities**
* WorshipSpot
