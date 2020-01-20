You can specify how killing someone with a certain weapon affects your pawn.

### Modding
```xml
<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRWeaponSettingsBase">
	<defName> YourReligionSettingsDefName </defName>
	<settings Class="ReligionsOfRimworld.ReligionSettings_Social">	
		<properties>
			<li Class="ReligionsOfRimworld.ReligionProperty_ThingDef">
				<propertyObject>Gun_PumpShotgun</propertyObject>
				<subject>
					…
				</subject>	
			</li>		
		</properties>		
	</settings>
</ReligionsOfRimworld.ReligionSettingsDef>
```

### Avaliable defs

**Thought**
* RoR_ThoughtWeaponKillBad
* RoR_ThoughtFoodGood

**Piety**
* RoR_PietyWeaponKillBad
* RoR_PietyWeaponKillGood
