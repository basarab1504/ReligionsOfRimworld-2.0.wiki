Religion talk is a recruiting ability of a follower of your religion to convert any other pawns.

### Modding
```xml
<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRTalksSettingsBase">
	<defName> YourReligionSettingsDefName </defName>
	<settings Class="ReligionsOfRimworld.ReligionSettings_ReligionTalks">
		<interaction>ReligionTalkDefault</interaction>
		<baseChanceOfConversation>0.05</baseChanceOfConversation>
		<moodFactorCurve>BadMoodHighChanceFactor</moodFactorCurve>
		<opinionFactorCurve>GoodOpinionFactor</opinionFactorCurve>
	</settings>
</ReligionsOfRimworld.ReligionSettingsDef>
```

**interaction** –  is an interaction scenario between two pawns. Put ReligionTalkDefault by default.

**moodFactorCurve** – Success chance of a talk may depend on a mood of a recruited pawn. There are two curves by default for you to choose:
1. BadMoodHighChanceFactor
2. GoodMoodHighChanceFactor

**opinionFactorCurve** - same as above but about opinion between recruiter and recruited pawn. GoodOpinionFactor and BadOpinionFactor curves by default for you: 
1. GoodOpinionFactor 
2. BadOpinionFactor

### Avaliable defs

**Interaction**
* ReligionTalkDefault

**Curves**
* GoodOpinionHighChanceFactor
* BadOpinionHighChanceFactor
* BadMoodHighChanceFactor
* GoodMoodHighChanceFactor
