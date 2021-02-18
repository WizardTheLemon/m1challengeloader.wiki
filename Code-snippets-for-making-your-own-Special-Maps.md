Extensive documentation of possible XML commands and list of usable items  
https://pastebin.com/raw/D7Mrr5Xn  
https://magickamods.tllps.com

## Give all players an item
```
<trigger id="giveStaff" repeat="10">     
    <then>
        <assignItem id="staff_heirloom_grandfather_clock"/>
    </then>
</trigger>
``` 
<br> 

***
## Cast magicks on players or have players cast magicks
```
<trigger id="shrinkP1" repeat="5" autorun="true">
        <if>
            <characterhealth id="player1" compareMethod="greater" health="0.1"/>
	</if>
        <then>
            <magick id="player1" magicktype="shrink"/>
        </then>
</trigger>
```
<br> 

***
## Cast weather magick or world magick
```
  <trigger id="weather" repeat="60">
    <then>
        <Magick position="0,0,0" magicktype="Rain" delay="0"/>
    </then>
  </trigger>
```
Instead of rain you can also write: `blizzard, thunders, nullify, sdeath, corporealize, timewarp`   
<br> 

***
## Boost an enemy unit
```
<trigger id="boostmonster1" repeat="5" autorun="true">
        <if>
            <characterhealth id="monster1" compareMethod="greater" health="0.3"/>
	</if>
        <then>
            <magick id="monster1" magicktype="performanceenchantment"/>
            <damage id="monster1" delay="0" ignoreShields="true">
                <damage attackProperty="damage" element="physical" magnitude="1" amount="-100" />
            </damage>
        </then>
</trigger>
```
Whenever you want a monster to be boosted like this, assign it the id "monster" upon spawn. Example:
```
<waveActions area="east" delay="0">
    <spawn type="orc_regular" nr="1" id="monster1"/>
</waveActions>
```
Only one monster with the id can exist at the same time. To have multiple enhanced monsters, you need to create addition triggers (boostmonster2, boostmonster3, etc) and assign the appropriate id to the spawned monster (monster2, monster3, etc).   
<br> 

***
## Disable/enable cast types
```
<disableCastType type="force / area / self / weapon"/>
<enableCastType type="force / area / self / weapon"/>

<disablePush/>
<enablePush/>
```