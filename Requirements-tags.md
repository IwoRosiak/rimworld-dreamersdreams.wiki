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

NOTE: ***Bolded and italicized*** arguments are subject to change, so be prepared to replace them with new versions (use only if no alternatives are available). **Bolded** arguments are not fully implemented and are placeholders, but won't cause any errors if used. You can use them and they will start working when they receive implementation.


# Mind states

Anything related to pawn's mind. 

**Available tags:**
* `<requiredMindStates>`
* `<conflictingMindStates>`
* `<requiredOneOfMindStates>`

**Available arguments:**
* **married**
* **bonded**
* hasFriend
* killer - _killed a humanoid pawn at some point (doesn't consider backstory)_
* guilty
* **hasEx** - _if you want to check if pawn was recently divorced use thought tags_
* aloneMap - _pawn is alone on the whole map_
* aloneWorld - _pawn is the only pawn in the faction/colony_

# Body states

Anything related to pawns physical body.

**Available tags:**
* `<requiredBodyStates>`
* `<conflictingBodyStates>`
* `<requiredOneOfBodyStates>`

**Available arguments:**
* young - _is pawn younger than 30_
* old - _is pawn older than 55 (I'm sorry if I offended someone with this :) )_
* male
* female
* wounded - _even smallest wound counts!_
* healthy - _no wounds and no illnesses_
* ill - _any hediff that causes "I'm ill" thought_
* hungry
* fed - _the opposite of hungry_
* starving - _remember, starving happens when pawn has 0% hunger_
* ***disabled*** - _is missing leg or arm_
* travelling - _is a caravan member?_

# Standing

Overall position of the pawn such as royal titles and status in the colony.

**Available tags:**
* `<requiredStanding>`
* `<conflictingStanding>`
* `<requiredOneOfStanding>`

**Available arguments:**
* prisoner
* colonist
* **guest**
* slave - _be careful when using it! Make sure to include Ideology tag!_

# Backstory

This checks backstory of the pawn for spawnCategories.

**Available tags:**
* `<requiredBackstory>`
* `<conflictingBackstory>`
* `<requiredOneOfBackstory>`

**Available arguments:**
* pirate
* imperialCommon
* outlander
* offworld
* tribal

WARNING: ***This requirement will be completely overhauled in the future. Using will carry risk of causing errors when loading defs after it is updated.***

# Mood

This requirement works differently from others. Using its tags you can declare a range that colonist mood can be in to trigger the dream.

**Available tags:**
* `<minMood>`
* `<maxMood>`

**Available arguments:**
* none - _the default, never use unless you are overriding parent dream_
* happy
* content
* neutral
* stressed
* onEdge
* aboutToBreak

<details>
  <summary>Example use:</summary>
  
```
<DreamersDream.DreamDef ParentName="FrighteningDream">
  <defName>DwarfAmbushDream</defName>
  <label>Dreamt about little dwarf</label>
  <description>I dreamt I walked around the forest with my friend and a little dwarf ambushed us and stabbed them with a tiny knife!</description>
  <maxMood>stressed</maxMood>
</DreamersDream.DreamDef>
```
This dream will be only triggered by pawn that is stressed or worse. If mood tag is not included it will default to lowest/highest mood possible for that pawn. This means that we don't need to include `<minMood>` tag. We could include it though if we want particular dream to trigger only when pawn is in specific mood:
```
<DreamersDream.DreamDef ParentName="FrighteningDream">
  <defName>DwarfAmbushDream</defName>
  <label>Dreamt about little dwarf</label>
  <description>I dreamt I walked around the forest with my friend and a little dwarf ambushed us and stabbed them with a tiny knife!</description>
  <minMood>stressed</minMood>
  <maxMood>stressed</maxMood>
</DreamersDream.DreamDef>
```
</details>

# Thoughts

This checks for thoughts.

**Available tags:**
* `<requiredThoughts>`
* `<conflictingThoughts>`
* `<requiredOneOfThoughts>`

**Available arguments:**
All thoughts available in defs. Use defName of the thought you want to make check for. Since there are a lot of them I won't include the list as these can be easily found in RimWorld files.