Your pawns can have some certain opinion about something and that affects on their mood, piety and opinion about some pawns.

### Modding

One of the main tools you can play with is the social settings. The System of the social settings gives you control over many aspects of your pawns’ life.

Use social settings if you want to specify:
* убийства (RoRKillSettingsBase)
* смерть (RoRDeathSettingsBase)
* еда (RoRFoodSettingsBase)
* убийства из оружия (RoRWeaponSettingsBase)
* мнение (RoROpinionSettingsBase)
* одежда (RoRApparelSettingsBase)

Firstly, let’s talk about structure of the Social settings file:
```xml
<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRBaseSettingsName">
	<defName>YourSettingsDefName</defName>
	<settings Class="ReligionsOfRimworld.ReligionSettings_Social">	
		<defaultProperty>
			<pawnCategory></pawnCategory>
			<subject>
				<propertyObject>...</propertyObject>
				<thought>...</thought>
				<opinionThought>...</opinionThought>
				<piety>...</piety>
			</subject>
			<witness>…</witness>
		</defaultProperty>
		<properties>
			<li>
				<subject>
					<propertyObject>...</propertyObject>
					<thought>...</thought>
					<opinionThought>...</opinionThought>
					<piety>...</piety>
				</subject>
				<witness>...</witness>
			</li>
		</properties>		
	</settings>
</ReligionsOfRimworld.ReligionSettingsDef>
```

**ParentName** - put the defName of desired base settings you want to set. For example – use RoRFoodSettingsBase if you start to make a food setting.

Then we have two tags: **defaultProperty** and **properties**:

**defaultProperty** - we can define a default property about situation we making property for in this one. Back to example about food ingestions – everything you describe in default property triggers every time your pawn eating any food.

**properties** - is a list of certain properties you create in.