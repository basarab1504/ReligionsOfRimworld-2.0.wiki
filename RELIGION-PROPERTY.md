Property is a unit of reflection and perception on something that happened.  you have to specify piety offsets only From our way of making religions. And the piety defines mood offset. That's the way we recommend you to create your Religion Properties.

But you are free to add the mood affection directly.

Let's clarify how all the things work: there is an event (e.g. someone was killed). And what we have here:
* a subject of the event (the killer), he killed someone
* an object of the event (the dead pawn), he died :(
* witnesses, pawns who saw this event.

You are free to select every aspect of this event and how pawns should reflect on it. the Piety offsets, the mood offsets, the opinion about certain roles of this event etc.

### Modding

**PUT A LABEL AND DESCRIPTION (optional) IF YOU WANT YOUR RELIGION to be DISPLAYED IN RELIGION MENU CORRECTLY.**

You can see, that is why Property has two categories:

1. **defaultProperty** - for example you want pawn to gain Piety every time he eats. Put your lines into defaultProperty.

2. **properties** - list of every available Property: 

Property itself has followings tags:

**subject** - inside this tag, you put what will pawn gain if he would be a subject of a situation.

**witness** - what pawn gains if he is a witness of the situation.

Structure of this tags are:

**propertyObject** - is an object, an entity your pawn thinks something about. Entities are different: an object, a religion group, etc. For example: you want to point that killing some animal is a sin for your religion. So put a defName of this animal inside propertyObject then.
```xml
<properties>
	<li Class="ReligionsOfRimworld.ReligionProperty_propertyObject">
		<propertyObject>Monkey</propertyObject>
		...
	</li>			
</properties> 
```

Alternatively, change the class of Property if you want to set some religion group as an propertyObject.
```xml
<properties>
	<li Class="ReligionsOfRimworld.ReligionProperty_ReligionGroupDef">
		<propertyObject>ReligionDefName</propertyObject>
		...
	</li>			
</properties> 
```

All avaliable workerClass:
* ReligionProperty_Default – только для указания defaultProperty
* ReligionProperty_ReligionDef
* ReligionProperty_ReligionGroupDef
* ReligionProperty_ThingDef
* ReligionProperty_ActivityTaskDef
* ReligionProperty_JobDef

**pawnCategory** - you can choose the category of pawns that is relatable for the situation you describe in your property.
* Everyone
* Peaceful
* Hostile
* SameFaction
* SameReligion
* SameReligionGroup
 
If you don’t select the category then it will be sat as Everyone by default. For example, you want your pawn to lose some piety after killing a colonist but if he was a hostile – it’s okay. For such things you create two properties with different pawnCategory.

**thought** - thought your pawn gains.

**opinionThought** - opinion thought your pawn gains.

**piety** - piety your pawn gains.

Table below will help you to choose a proper tag for your settings:

| Settings | Tags | thought as subject | opinion as subject | piety as subject | thought as witness | opinion as witness  | piety as witness |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Opinion | ReligionProperty_ReligionGroupDef, ReligionProperty_ReligionDef | no | no | no | no | yes | no |
| Kill | All | yes | no | yes | yes | yes (about killer) | yes |
| Death | All | no | no | no | yes | no | yes |
| Food | ReligionProperty_ThingDef | yes | no | yes | no | no | no |
| Weapon | ReligionProperty_ThingDef | yes | no | yes | yes | no | yes |
| Apparel and its stuff | ReligionProperty_ThingDef | yes | no | yes | no | no | no |
| Activities* | ReligionProperty_ActivityTaskDef | yes | no | yes | yes | no | yes |
| Pray | ReligionProperty_JobDef | yes | no | yes | no | no | no |

* Subject here is a preacher and witness is a parishioner