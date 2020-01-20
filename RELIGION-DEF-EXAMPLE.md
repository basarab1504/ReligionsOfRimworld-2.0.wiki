```xml
<?xml version="1.0" encoding="utf-8" ?>
<Defs>

	<ReligionsOfRimworld.ReligionGroupTagDef>
		<defName>ReligionExampleGroupDefName</defName>
		<label>ReligionExampleGroup label</label>
		<description>ReligionExampleGroup description</description>
	</ReligionsOfRimworld.ReligionGroupTagDef>
	<ReligionsOfRimworld.ReligionDef>
		<defName>ReligionExampleDefName</defName>
		<label>RReligionExampleDef label</label>
		<description>ReligionExampleDef description</description>
		<settingsDefs>
			<li>REM_NeedPietySettings</li>
			<li>REM_JoiningCriteriaSettings</li>
			<li>REM_TalksSettings</li>
			<li>REM_IncidentsSettings</li>
			<li>REM_MentalBreaksSettings</li>
			<li>REM_OpinionSettings</li>
			<li>REM_KillSettings</li>
			<li>REM_FoodSettings</li>
			<li>REM_WeaponSettings</li>
			<li>REM_ApparelSettings</li>
			<li>REM_AllowedBuildingsSettings</li>
			<li>REM_WorshipSettings</li>
			<li>REM_PrayingSettings</li>
		</settingsDefs>
	</ReligionsOfRimworld.ReligionDef>

	<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRNeedSettingsBase">
		<defName>REM_NeedPietySettings</defName>
		<settings Class="ReligionsOfRimworld.ReligionSettings_PietyNeed">
			<pietyNeed></pietyNeed>
			<needThought></needThought>
		</settings>
	</ReligionsOfRimworld.ReligionSettingsDef>

	<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRJoiningCriteriaBase">
		<defName>REM_JoiningCriteriaSettings</defName>
		<settings Class="ReligionsOfRimworld.ReligionSettings_JoiningCriteria">
			<criteria>		
			</criteria>
		</settings>
	</ReligionsOfRimworld.ReligionSettingsDef>	

	<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRTalksSettingsBase">
		<defName>REM_TalksSettings</defName>
		<settings Class="ReligionsOfRimworld.ReligionSettings_ReligionTalks">
			<interaction></interaction>
			<moodFactorCurve></moodFactorCurve>
			<opinionFactorCurve></opinionFactorCurve>
		</settings>
	</ReligionsOfRimworld.ReligionSettingsDef>

	<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRIncidentsBase">
		<defName>REM_IncidentsSettings</defName>
		<settings Class="ReligionsOfRimworld.ReligionSettings_Incidents">	
			<incidents>
			</incidents>		
		</settings>
	</ReligionsOfRimworld.ReligionSettingsDef>

	<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRMentalBreaksBase">
		<defName>REM_MentalBreaksSettings</defName>
		<settings Class="ReligionsOfRimworld.ReligionSettings_MentalBreaks">	
			<mentalBreaks>
			</mentalBreaks>		
		</settings>
	</ReligionsOfRimworld.ReligionSettingsDef>

	<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoROpinionSettingsBase">
		<defName>REM_OpinionSettings</defName>
		<settings Class="ReligionsOfRimworld.ReligionSettings_Social">	
			<defaultProperty>
			</defaultProperty>
			<properties>
			</properties>		
		</settings>
	</ReligionsOfRimworld.ReligionSettingsDef>

	<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRKillSettingsBase">
		<defName>REM_KillSettings</defName>
		<settings Class="ReligionsOfRimworld.ReligionSettings_Social">	
			<defaultProperty>
			</defaultProperty>
			<properties>
			</properties>				
		</settings>
	</ReligionsOfRimworld.ReligionSettingsDef>

	<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRDeathSettingsBase">
		<defName>MCN_DeathSettings</defName>
		<settings Class="ReligionsOfRimworld.ReligionSettings_Social">	
		<properties>
			<defaultProperty>
			</defaultProperty>
			<properties>
			</properties>		
		</settings>
	</ReligionsOfRimworld.ReligionSettingsDef>

	<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRFoodSettingsBase">
		<defName>REM_FoodSettings</defName>
		<settings Class="ReligionsOfRimworld.ReligionSettings_Social">	
			<defaultProperty>
			</defaultProperty>
			<properties>
			</properties>		
		</settings>
	</ReligionsOfRimworld.ReligionSettingsDef>

	<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRWeaponSettingsBase">
		<defName>REM_WeaponSettings</defName>
		<settings Class="ReligionsOfRimworld.ReligionSettings_Social">	
			<defaultProperty>
			</defaultProperty>
			<properties>
			</properties>			
		</settings>
	</ReligionsOfRimworld.ReligionSettingsDef>

	<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRApparelSettingsBase">
		<defName>REM_ApparelSettings</defName>
		<settings Class="ReligionsOfRimworld.ReligionSettings_Social">	
			<defaultProperty>
			</defaultProperty>
			<properties>
			</properties>			
		</settings>
	</ReligionsOfRimworld.ReligionSettingsDef>	

	<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRAllowedBuildingsSettingsBase">
		<defName>REM_AllowedBuildingsSettings</defName>
		<settings Class="ReligionsOfRimworld.ReligionSettings_AllowedBuildings">	
			<allowedBuildings>
			</allowedBuildings>	
		</settings>
	</ReligionsOfRimworld.ReligionSettingsDef>

	<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRWorshipSettingsBase">
		<defName>REM_WorshipSettings</defName>
		<settings Class="ReligionsOfRimworld.ReligionSettings_ReligionActivity">	
			<defaultProperty>
			</defaultProperty>
			<properties>
			</properties>		
		</settings>
	</ReligionsOfRimworld.ReligionSettingsDef>

	<ReligionsOfRimworld.ReligionSettingsDef ParentName="RoRPrayingSettingsBase">
		<defName>REM_PrayingSettings</defName>
		<settings Class="ReligionsOfRimworld.ReligionSettings_Prayings">
			<prayNeed></prayNeed>
			<defaultProperty>
			</defaultProperty>
			<properties>
			</properties>		
		</settings>
	</ReligionsOfRimworld.ReligionSettingsDef>				
</Defs>
```