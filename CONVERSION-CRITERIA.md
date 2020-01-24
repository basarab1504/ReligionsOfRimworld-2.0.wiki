Religion can have some criterias about the pawn. For example, every «Followers of Great Bloody Demon» follower should be a cannibal, probably with an eye implant and definitely not being kind.

For such purposes, you are able to make criteria of for these types:
* gender
* body implants
* traits

### Modding
```xml
<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRJoiningCriteriaBase">
	<defName> YourReligionSettingsDefName </defName>
	<settings Class="ReligionsOfRimworld.ReligionSettings_JoiningCriteria">
		<criteria>
			<li Class="ReligionsOfRimworld.JoiningCriteria_СlassName">
				<Criteria>…</Criteria>
				<importance>Important</importance>
				<shouldHave>true</shouldHave>				
			</li>
		</criteria>
	</settings>
</ReligionsOfRimworld.ReligionSettingsDef>
```

You choose the type by a class you put in a criteria: 
* JoiningCriteria_Gender
* JoiningCriteria_Hediff - if you want select any body implants/deseases
* JoiningCriteria_Trait
* JoiningCriteria_Race - if you want select list (or only one) race
* JoiningCriteria_RaceGroupName - if you want select every race with similar name (like Androids)

JoiningCriteria_RaceGroupName criteria contains string value so be aware if you put something like "Elf" it would affect on every race which name contains "Elf"

**importance** - critical importance is a 100% chance to your pawn fits or does not fit this criteria and Low is 25%.

There is 4 level of importance:
* Low
* Regular
* Important
* Critical

**shouldHave** - a flag that indicates “should” your pawn has that thing you put in a criteria or not. 

We still want to make criteria for «Followers of Great Bloody Demon» religion:

```xml
<li Class="ReligionsOfRimworld.JoiningCriteria_Hediff">
	<Criteria>BionicEye</Criteria>
	<importance>Important</importance>
	<shouldHave>true</shouldHave>			
</li>
<li Class="ReligionsOfRimworld.JoiningCriteria_Trait">
	<Criteria>Cannibal</trait>
	<importance>Critical</importance>
	<shouldHave>true</shouldHave>			
</li>
<li Class="ReligionsOfRimworld.JoiningCriteria_Trait">
	<Criteria>Kind</Criteria>
	<importance>Regular</importance>
	<shouldHave>false</shouldHave>			
</li>
<li Class="ReligionsOfRimworld.JoiningCriteria_Race">
	<criteria>
		<li>Human</li>
		<li>SomeRaceDef</li>
	</criteria>
	<importance>Regular</importance>		
</li>
<li Class="ReligionsOfRimworld.JoiningCriteria_RaceGroupName">
	<criteria>Android</criteria>
	<importance>Critical</orimportance>
	<shouldHave>false</shouldHave>			
</li>
```