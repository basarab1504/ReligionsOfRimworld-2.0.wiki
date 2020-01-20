### Modding

```xml
<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRFoodSettingsBase">
	<defName>YourReligionSettingsDefName</defName>
	<settings Class="ReligionsOfRimworld.ReligionSettings_Social">	
		<defaultProperty>
			<propertyObject>…</propertyObject>
			<subject>…</subject>		
		</defaultProperty>
	</settings>
</ReligionsOfRimworld.ReligionSettingsDef>
```

Tip: in these settings you better use a subject property and its class as  ReligionProperty_ThingDef.

Feature of game logic is if you want to define any properties about eating a panther – note that eating a panther is two separate process of eating its corpse or its meat. You have to put defName of panther corpse (Corpse_Panther) or a panther meat (Meat_Panther). That works with all species with meat.

### Avaliable defs
**Thought**
* RoR_ThoughtFoodBad
* RoR_ThoughtFoodGood

**Piety**
* RoR_PietyFoodBad
* RoR_PietyFoodGood
