If you have played RimWorld you surely know what it’s like to see a pawn breakdown. There is a special breakdown in this mod – Religious Breakpoint. Pawn loses his religion after this one. Put him in a Mental Breaks list if you want to.

### Modding
```xml
<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRMentalBreaksBase">
	<defName> YourReligionSettingsDefName </defName>
	<settings Class="ReligionsOfRimworld.ReligionSettings_MentalBreaks">	
		<mentalBreaks>
			<li>ReligiousBreakpoint</li>
			<li>…</li>
		</mentalBreaks>		
	</settings>
</ReligionsOfRimworld.ReligionSettingsDef>
```

### Avaliable defs

* ReligiousBreakpoint