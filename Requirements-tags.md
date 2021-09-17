# Dream requirements
All dreams created in defs can be filled up with specific requirements. This system is constantly being expanded. This guide will explain to you how to insert requirement tag and provide list with possible arguments for those tags.

# How to add a tag?
Let's take one of my favourite dreams in the mod as an example.
`  `
  `<DreamersDream.DreamDef ParentName="FrighteningDream">`
    `<defName>DwarfAmbushDream</defName>`
    `<nullifyingTraits>`
      `<li>Bloodlust</li>`
      `<li>Psychopath</li>`
    `</nullifyingTraits>`
    `<label>Dreamt about little dwarf</label>`
    `<description>I dreamt I walked around the forest with my friend and a little dwarf ambushed us and stabbed them with a tiny knife!</description>`
  `</DreamersDream.DreamDef>`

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
    

