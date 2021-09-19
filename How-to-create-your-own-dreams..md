Creating your own dreams is a really simple process!

NOTE: This guide assumes you have a basic knowledge of XML. No experience in C# needed.

# How dreams are built

This is basic structure of a dream in DD:
``` 
  <DreamersDream.DreamDef> //this tag needs to be exactly that in order to bind the def with its C# class. 
    <defName>DreamPleasentThings</defName> //Name of the definition in the files. This name could be anything (technically) as long as it is unique (RimWorld will throw error at you if it finds duplicates).
    <label>Dreamt about pleasant things</label> //Label is what appears in pawns needs tab
    <description>I don't really remember my dreams from tonight, but when I awoke I simply felt better.</description> //This part will appear when you hoover your mouse over the thought in pawns mood tab.
    <tags>
      <li>PleasantDream</li> //tags is our way of declaring the chances and impact of the dream. There are several categories available which will be listed at the end.  
    </tags>
  </DreamersDream.DreamDef>`
``` 
``` 
  <DreamersDream.DreamDef Name="BaseDream" Abstract="True">
    <showBubble>true</showBubble>
    <thoughtClass>DreamersDream.Thought_Dream</thoughtClass>
    <durationDays>0.8</durationDays>
    <stackLimit>1</stackLimit>
    <stages>
      <li>
        <label>NoLabel</label>
        <description>NoDescription</description>
        <baseMoodEffect>0</baseMoodEffect>
      </li>
    </stages>
  </DreamersDream.DreamDef>
``` 