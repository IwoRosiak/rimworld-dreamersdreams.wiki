# Dream requirements
All dreams created in defs can be filled up with specific requirements. This system is constantly being expanded. This guide will explain to you how to insert requirement tag and provide list with possible arguments for those tags.

# How to add a tag?
Let's take one of my favourite dreams in the mod as an example.
```
<DreamersDream.DreamDef ParentName="FrighteningDream">
  <defName>DwarfAmbushDream</defName>
  <label>Dreamt about little dwarf</label>
  <description>I dreamt I walked around the forest with my friend and a little dwarf ambushed us and stabbed them with a tiny knife!</description>
</DreamersDream.DreamDef>
```
Let's say we want to make this dream available only for pawns who have any friend in their social tab. To do that we will use DD custom tag `<requiredMindState>`. Since requiredMindState is a list, we will have to also include `<li>` tags within it.
```
<DreamersDream.DreamDef ParentName="FrighteningDream">
  <defName>DwarfAmbushDream</defName>
  <label>Dreamt about little dwarf</label>
  <description>I dreamt I walked around the forest with my friend and a little dwarf ambushed us and stabbed them with a tiny knife!</description>
  <requiredMindStates>
    <li>hasFriend</li>
  </requiredMindStates>
</DreamersDream.DreamDef>
```
This will make sure that pawns with no friends will not experience this dream. But what if we want to do the opposite now? We can use the opposite tag `<conflictingMindStates>`. The mod features more XML tags which will be listed below with all possible arguments for them.

In general, there are three types of tags: required, conflicting and requiredOneOf. The "reguiredOneOf" tag will allow the dream if only one of the arguments is passes the check (you can read it as ARGUMENT1 OR ARGUMENT2).

# Mind states

**Available tags:**
* `<requiredMindStates>`
* `<conflictingMindStates>`
* `<requiredOneOfMindStates>`

**Available arguments:**
* married
* bonded
* hasFriend
* killer - _killed a humanoid pawn at some point (doesn't consider backstory)_
* guilty
* hasEx - _if you want to check if pawn was recently divorced use thought tags_
* aloneMap - _pawn is alone on the whole map_
* aloneWorld - _pawn is the only pawn in the faction/colony_

The tags:
-requiredBackstory
-requiredOneOfBackstory
-conflictingBackstory

-requiredStanding
-requiredOneOfStanding
-conflictingStanding

-requiredHealth
-requiredOneOfHealth
-conflictingHealth

-requiredSocial
-requiredOneOfSocial
-conflictingSocial

-minMood
-maxMood

Each of those XML tags can be filled up with content that tells the mod about this dream. For example \<requiredSocial>\<li>married\</li>\</requiredSocial> will cause the dream to be available only to married pawns (whereas conflictingSocial would do the opposite).

The arguments for each of tags are:

StandingStatus
* prisoner,
* colonist,
* guest,
* slave
    
HealthStatus
* wounded,
* healthy,
* ill,
* hungry,
* fed,
* starving

SocialStatus
* married,
* bonded,
* befriended,
* killer,
* guilty,
* hasEx,
* lonely

MoodStatus
* none (default),
* happy,
* content,
* neutral,
* stressed,
* onEdge,
* aboutToBreak

BackstoryCategory
* pirate,
* imperialCommon,
* outlander,
* offworld,
* tribal
    

