## Getting started
1. Create a new folder inside `..\Challengeloader Maps\Modded\`
    * The name of the folder has to start with "Basic Maps - " or "Special Maps - " followed by a name of your choice
2. Copy an original or an already modded challenge file into your folder (give credit when using someone else's work)
3. Start editing the file in the editor of your choice

## Additional step when creating **Special Maps** 
Inside your new folder you have to add an xml file called `description.xml` which holds info about your maps.  
Simply copy `template-description` into your folder and rename it.

<br>

<img src="https://i.imgur.com/PmhPAWX.jpg" width="45%"/>
<img src="https://i.imgur.com/xpmpzEZ.jpg" width="45%"/>
<br><br><br>

# Limitations for Basic Maps
* You can change the spawn area, nr and delay freely
* You can add the tag `<spawn>` freely
* You can change the spawn type, but it has to be a **monster that exists in the vanilla** challenge
* You can unlock magicks (e.g. `<unlockMagick magicktype="Haste" delay="0" />`)
* You can NOT add new triggers
* You can NOT use the following: `<disableElement>, <assignItem>, <spawnItem>, <magick>`    

<p align="center">left: original chs_mines, right: modified chs_mines (Superhard)<br>
<img src="https://i.imgur.com/ujPcjvk.png"/>
</p>

