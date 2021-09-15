There are few tags you can put in DreamDef to customise it. 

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
    

