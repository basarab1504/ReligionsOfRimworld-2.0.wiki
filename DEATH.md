No need to use subject tag here because a dead pawn doesn’t have to gain any thoughts, etc.

```xml
<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRDeathSettingsBase">
	<defName> YourReligionSettingsDefName </defName>
	<settings Class="ReligionsOfRimworld.ReligionSettings_Social">	
		<properties>
			<li Class="ReligionsOfRimworld.ReligionProperty_ReligionGroupDef">
				<religionGroupTagObject> ReligionGroupDefName </religionGroupTagObject>
				<witness>
					…
				</witness>				
			</li>
			<li Class="ReligionsOfRimworld.ReligionProperty_ThingDef">
				<propertyObject>Monkey</propertyObject>
				<witness>
					…
				</witness>
			</li>			
		</properties>		
	</settings>
</ReligionsOfRimworld.ReligionSettingsDef>
```

### Avaliable defs

**Thought**
* RoR_ThoughtDeathBad
* RoR_ThoughtDeathGood

**Piety**
* RoR_PietyDeathBad
* RoR_PietyDeathGood
