Incidents are events happen sometimes. Alpha beavers, toxic fallouts, etc. 

For religion there is a special kind of incident - Religious Providence. When a religious providence happens to a pawn, he either loses religion or gains a new one. As planned, we would have placed this incident by default, but decided to leave the players with the ability to select everything, to the smallest detail.

### Modding 

Put defName of this event if you want him to happen to pawns of your religion:

```xml
<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRIncidentsBase">
	<defName>YourReligionSettingsDefName</defName>
	<settings Class="ReligionsOfRimworld.ReligionSettings_Incidents">	
		<incidents>
			<li>ReligiousProvidence</li>
			<li>…</li>
		</incidents>		
	</settings>
</ReligionsOfRimworld.ReligionSettingsDef>
```

You surely can add any other incidents in this list.

### Avaliable defs

* ReligiousProvidence
