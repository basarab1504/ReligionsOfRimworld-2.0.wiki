Prayers can be an important mechanic of your religion. Characters will come to the main building of your religion, and if there is free space, they will pray next to it.

Prayers can increase piety, influence mood, depending on the type of religion you have.

### Modding

If you want to use it, you need to create the appropriate setting:
```xml
<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRPrayingSettingsBase">
	<defName>YourReligionSettingsDefName</defName>
	<settings Class="ReligionsOfRimworld.ReligionSettings_Prayings">
		<prayNeed>…</prayNeed>
		<property Class="ReligionsOfRimworld.ReligionProperty_JobDef">
			<propertyObject>TestPray</propertyObject>
			<subject>
				<piety>YourPietyDefName</piety>
			</subject>
		</property>
	</settings>
</ReligionsOfRimworld.ReligionSettingsDef>
```xml

**prayNeed** - need, the scale of which will gradually fall, and replenish when the character is praying.

**property** - property in which it is necessary to specify the class "ReligionsOfRimworld.ReligionProperty_JobDef" since we will put a link to our "job" there.

### Avaliable defs

**prayNeed**
*Pray

**Job**
* PrayJob

**Piety**
* RoR_PietyPraySmall
* RoR_PietyPrayAverage
* RoR_PietyPrayGreat

