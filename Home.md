# Religion

Religion is a source of rules of conduct for a character who has a certain faith. Religion influences many aspects of a character’s life and has the following parameters:

* Piety
* Conversion criteria
* Conversion by talk
* Conversion incidents
* Conversion mental breaks 
* Opinion
* Certain creatures kill
* Certain creatures death
* Certain creatures ingestion
* Holy/banned weapon
* Apparel and stuff it’s made of
* Religion buildings
* Worships
* Prayings

### Modding
In order to create your religion you need to have some basic skills in working with XML files and have an idea of how mods work in RimWorld. An excellent tutorial for those who come across Rimworld modding for the first time is presented here (LINK).
To start creating a religion you need to create a new XML file in which you want to put the following code:
Any XML file must contain the following tags:
```xml
<?xml version="1.0" encoding="utf-8" ?>
<Defs>
…
</Defs>
```
We will write our code inside this tags:
```xml
<ReligionsOfRimworld.ReligionDef>
		<defName>YourReligionDefName</defName>
		<label>YourReligionLabel</label>
		<description>YourReligionDescription</description>
		<groupTag>ReligionGroupTag</groupTag>
		<settingsDefs>
			…settings list defNames…
		</settingsDefs>
	</ReligionsOfRimworld.ReligionDef>
```
* **groupTag** – tag of religion group.
* **settingsDefs** – list of religion settings.
