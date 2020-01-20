Activities is what your pawns do, and what you indicated to them in the schedule. Worships / sacrifices / whatever. Activities have a positive effect (or negative, why would you really need such a thing?) on the Piety, increasing its values. Activities may require resources — things that are necessary to carry out an activity.

### Modding
```xml
<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRWorshipSettingsBase">
	<defName>YourReligionSettingsDefName</defName>
	<settings Class="ReligionsOfRimworld.ReligionSettings_ReligionActivity">	
		<properties>
			<li Class="ReligionsOfRimworld.ReligionProperty_ActivityTaskDef">
				<propertyObject>ActivityTaskDefName</propertyObject>
			</li>
		</properties>
	</settings>
</ReligionsOfRimworld.ReligionSettingsDef>
```

To create a new activity, you must add an existing ActivityTaskDef to Properties, or make a new ActivityTaskDef.
```xml
<ReligionsOfRimworld.ActivityTaskDef>
	<defName>YourActivityTaskDef</defName>
	<label>YourActivityTaskDefLabel</label>
	<description>YourActivityTaskDefDescription</description>
	<ingredientValueGetterClass>IngredientValueGetter_Volume</ingredientValueGetterClass>
	<thingDefsCount>
		<li>
			<thing>ThingDefName</thing>
			<count>1</count>
		</li>			
	</thingDefsCount>
	<activityJobQueue>activityJobQueueDefName</activityJobQueue>
</ReligionsOfRimworld.ActivityTaskDef>
```

### Avaliable defs

**ActivityTaskDef**
* RoR_TaskWorship

**ActivityJobQueueDef**
* RoR_WorshipQueue
* RoR_SacrificeQueue 

**Piety**
* RoR_PietyWorshipSmall
* RoR_PietyWorshipAverage
* RoR_PietyWorshipGreat

**Jobs**
* ReadPrayers
* ListenPrayers
* Sacrifice
