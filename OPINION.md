Pawns have an opinion about each other, which depends on their deeds, bloodlines, etc.

Religion can be an extra reason for your pawn to make on opinion about someone. Pawn can like or hate someone basing on his religion.

### Modding

Use ReligionProperty_ReligionGroupDef or ReligionProperty_ReligionDef class if you want your religion to have an opinion about religion or religion group you put in.
```xml
<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoROpinionSettingsBase">
	<defName>YourReligionSettingsDefName</defName>
	<settings Class="ReligionsOfRimworld.ReligionSettings_Social">	
		<defaultProperty>
			<propertyObject>ReligionGroupDefName</propertyObject>
			<witness>
			<opinionThought>…</opinionThought>
			</witness>		
		</defaultProperty>
	</settings>
</ReligionsOfRimworld.ReligionSettingsDef>
```

Don’t forget to specify workerClass which have to be ReligionsOfRimworld.ThoughtWorker_ReligionOpinion.

### Avaliable defs

**OpinionThought**
* RoR_ThoughtOpinionBad
* RoR_ThoughtOpinionGood
