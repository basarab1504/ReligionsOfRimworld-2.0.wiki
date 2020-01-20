Define an apparel you want to affect on your pawn. The amount of clothes on the pawn multiplies the effect.

### Modding
```xml
<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRApparelSettingsBase">
	<defName>RoRApparelSettingsTest</defName>
	<settings Class="ReligionsOfRimworld.ReligionSettings_Social">	
	<properties>
		<li Class="ReligionsOfRimworld.ReligionProperty_ThingDef">
			<propertyObject>Apparel_CowboyHat</propertyObject>
			<subject>
				…
			</subject>
		</li>	
	</properties>		
	</settings>
</ReligionsOfRimworld.ReligionSettingsDef>
```

Making thought/piety you have to set 25 stages. Your pawn has five levels of Piety and so multiplies it on max amount of clothes he may wear. Every five levels describe your pawn state depending on 1 to 5 clothes on him. 

Don’t forget to choose a workerClass:

For thoughts:
* ReligionsOfRimworld.ThoughtWorker_ReligionApparel
* ReligionsOfRimworld.ThoughtWorker_ReligionApparelStuff

For Piety:
* ReligionsOfRimworld.PietyWorker_ReligionApparel
* ReligionsOfRimworld.PietyWorker_ReligionApparelStuff

```xml
<ThoughtDef>
	<defName>YourThoughtDefName</defName>
	<workerClass>ReligionsOfRimworld.ThoughtWorker_ReligionApparel</workerClass>
	<validWhileDespawned>true</validWhileDespawned>
	<stages>
		<li>
			<label>don't like {0}</label>
			<description>…</description>
			<baseMoodEffect>-3</baseMoodEffect>
		</li>
		<li>
			<label>don't like {0}</label>
			<description>…</description>        
			<baseMoodEffect>-5</baseMoodEffect>
		</li>
		<li>
			<label>don't like {0}</label>
			<description>…</description>
			<baseMoodEffect>-7</baseMoodEffect>
		</li>
		<li>
			<label>don't like {0}</label>
			<description>…</description>
			<baseMoodEffect>-10</baseMoodEffect>
		</li>
		<li>
			<label>don't like {0}</label>
			<description>…</description>
			<baseMoodEffect>-15</baseMoodEffect>
		</li>
		…
	</stages>
</ThoughtDef>
```

### Avaliable defs

**Thought**
* RoR_ThoughtApparelBad
* RoR_ThoughtApparelGood
* RoR_ThoughtApparelStuffBad
* RoR_ThoughtApparelStuffGood

**WorkerClass** - ReligionsOfRimworld.ThoughtWorker_ApparelStuff

**Piety**
* RoR_PietyApparelBad
* RoR_PietyApparelGood
* RoR_PietyApparelStuffBad
* RoR_PietyApparelStuffGood

**WorkerClass** - ReligionsOfRimworld.PietyWorker_ApparelStuff


