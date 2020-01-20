The Piety value ranges from 0 to 100. The Player mission is to keep the piety level on the Satisfied level at least to avoid a bad mood.

Your characters create memories of their deeds Doing virtues and sins. Your pawn will reflect on killing a holy animal, wearing apparel from stuff which isn’t allowed etc.

### Modding

There are two types of Piety:
* Piety memory: the pawn would gain it right after some accident (someone died or killed, some food was eated etc)
* Piety situational: continues until the cause exists (wearing banned apparel)

Let'a create piety memory:
```xml
<ReligionsOfRimworld.PietyDef>
	<defName>PietyDefName</defName>
	<durationDays>1</durationDays>
	<stages>
		<li>
			<label>…</label>
			<description>…</description>
			<pietyOffset>…</pietyOffset>
		</li>
		<li>..></li>
	</stages>
</ReligionsOfRimworld.PietyDef>
```
**durationDays** – use fractional values if you want to specify duratuon less than a day (e.g. 12 hours = 0.5 day)

**pietyOffset** - your piety increases or decreases by this value (ranges from -100 to 100)

Let's create situational piety
```xml
<ReligionsOfRimworld.PietyDef>
	<defName>PietyDefName</defName>
	<workerClass>ReligionsOfRimworld.PietyWorker_ApparelStuff</workerClass>
	<stages>
		<li>
			<label>…</label>
			<description>…</description>
			<pietyOffset>…</pietyOffset>
		</li>
		<li>..></li>
	</stages>
</ReligionsOfRimworld.PietyDef>
```
**workerClass** - Put the handler of your piety

**Avaliable workerClasses:**
* PietyWorker_Apparel
* PietyWorker_ApparelStuff

**pietyOffset** - Your piety increases or decreases by this value (ranges from -100 to 100)