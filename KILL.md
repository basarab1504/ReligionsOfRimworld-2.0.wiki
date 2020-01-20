### Modding

```xml
<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRKillSettingsBase">
	<defName> YourReligionSettingsDefName </defName>
	<settings Class="ReligionsOfRimworld.ReligionSettings_Social">	
		<properties>
			<li Class="ReligionsOfRimworld.ReligionProperty_ReligionGroupDef">
				<propertyObject>ReligionGroupDefName</propertyObject>
				<subject>
					…
				</subject>
				<witness>
					…
				</witness>
			</li>
			<li Class="ReligionsOfRimworld.ReligionProperty_ThingDef">
				<propertyObject>Monkey</propertyObject>
				<subject>
					…
				</subject>
				<witness>
					…
				</witness>
			</li>			
		</properties>		
	</settings>
</ReligionsOfRimworld.ReligionSettingsDef>
```

### Avaliable defs

**OpinionThought**
* RoR_ThoughtOpinionBad
* RoR_ThoughtOpinionGood

**Thought**
* RoR_ThoughtKillBad
* RoR_ThoughtKillGood

**Piety**
* RoR_PietyKillBad
* RoR_PietyKillGood
