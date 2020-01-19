Religion setting is a functional unit of your religion. Every setting you chosed players could find in codex placed in Religion tab. 

### Modding

You have two important steps creating new setting:
* put the right name ParentName from base setting
* set a proper SettingClass from a base class

We are strongly advise you to use some tag-prefix or something like an abbreviation of your religion. For example: you created a religion called «Followers of Great Bloody Demon" and would to set a Food setting. so we are recommend you to use a prefix-tag like «GBD_FoodSettings":
``` xml
	<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRSettingsNameBase">
		<defName>YourReligionSettingsDefName</defName>
		<settings Class="ReligionsOfRimworld.ReligionSettings_SettingsName">	
			…settings functionality…
		</settings>
	</ReligionsOfRimworld.ReligionSettingsDef>
	</ReligionsOfRimworld.PietyDef>
```