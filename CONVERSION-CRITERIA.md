Religion can have some criterias about the pawn. For example, every «Followers of Great Bloody Demon» follower should be a cannibal, probably with an eye implant and definitely not being kind.

For such purposes, you are able to make criteria of for these types:
* gender
* body implants
* traits

### Modding
```xml
<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRJoiningRestrictionBase">
	<defName> YourReligionSettingsDefName </defName>
	<settings Class="ReligionsOfRimworld.ReligionSettings_JoiningRestriction">
		<criteria>
			<li Class="ReligionsOfRimworld.ReligionCriteria_СlassName">
				<Criteria>…</Criteria>
				<importance>Important</importance>
				<shouldHave>true</shouldHave>				
			</li>
		</criteria>
	</settings>
</ReligionsOfRimworld.ReligionSettingsDef>
```

You choose the type by a class you put in a criteria: 
* ReligionCriteria_Gender
* ReligionCriteria_Hediff - if you want select any body implants/deseases
* ReligionCriteria_Trait

**importance** - critical importance is a 100% chance to your pawn fits or does not fit this criteria and Low is 25%.

There is 4 level of importance:
* Low
* Regular
* Important
* Critical

**shouldHave** - a flag that indicates “should” your pawn has that thing you put in a criteria or not. 

We still want to make criteria for «Followers of Great Bloody Demon» religion:

```xml
<li Class="ReligionsOfRimworld.ReligionCriteria_Hediff">
	<Criteria>BionicEye</Criteria>
	<importance>Important</importance>
	<shouldHave>true</shouldHave>			
</li>
<li Class="ReligionsOfRimworld.ReligionCriteria_Trait">
	<Criteria>Cannibal</trait>
	<importance>Critical</importance>
	<shouldHave>true</shouldHave>			
</li>
<li Class="ReligionsOfRimworld.ReligionCriteria_Trait">
	<Criteria>Kind</Criteria>
	<importance>Regular</importance>
	<shouldHave>false</shouldHave>			
</li>
```