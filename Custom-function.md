# Custom function

## QSWEP.StartNet(str netname,...,str nettype = 'Broadcast',... sendargs)

~~~lua
if SERVER then

QSWEP.StartNet('netname','str',0,true)

QSWEP.ReadNet('netname',function(p,s,n,b)
    print(s,n,b)
end

else

QSWEP.ReadNet('netname',function(p,s,n,b)
    print(s,n,b)

    QSWEP.StartNet('netname',s,n,b)
end)

end
~~~

You will see str, 0, true on both the server and the client

~~~lua
if SERVER then

QSWEP.StartNet('netname','str',0,true,'Send',Entity(1))

else

QSWEP.ReadNet('netname',function(p,s,n,b)
    print(s,n,b)
end)

end
~~~

Player 1 will see str, 0, true

## QSWEP.ReadNet(str netname,function)

~~~lua
if SERVER then

QSWEP.StartNet('netname','nice','Send',Entity(1))

else

QSWEP.ReadNet('netname',function(p,s)
    print(s)
end)

end
~~~

Player 1 will see nice

## QSWEP.AddHook(str hookname,function,str hookid = nil)

Just like hook.Add, except that the default id is 'qtg_weapon_base'

## QSWEP.Error(str,bool = false)

Just like error  
If bool is true, sending errors will stop

## QSWEP.Assert(bool,str,bool = false)

Just like assert

## QSWEP.IsValid(...)

It is exactly the same as the IsValid function, but you can enter multiple variables (the IsValid function is replaced by default)

~~~lua
if QSWEP.IsValid(Entity(1),Entity(2),Entity(3)) then
    print('all valid')
end
~~~

## QSWEP.PlyUseQWEP(ent player)

Check if the player's weapon is a qtg weapon base weapon

## QSWEP.PlayerCarryingQTGWeapon(ent player)

Second name of QSWEP.PlyUseQWEP

## (Client) QSWEP.GetCrosshairColor(bool)

Get the color of the crosshair, bool is true will ignore the npc camp

## (Client) draw.Circle(num x,num y,num radius,num seg,color = nil)

Draw a solid circle

## (Client) draw.GetCircleTbl(num x,num y,num radius,num seg)

Returns a table of solid circles

## (Client) draw.HollowCircle(num x,num y,num radius,num seg,color)

### You should not use this, you should use surface.DrawCircle

Draw a hollow circle

## QSWEP.AddSound(str name,num channel,num volume,num soundlevel,num pitch,str or tab sound)

Similar to sound.Add, not even useful

~~~lua
QSWEP.AddSound('enzo_engine_idle',CHAN_STATIC,1.0,80,{95,110},'vehicles/enzo/idle.wav')
~~~

Add sound

## QSWEP.AddSoundTbl(tab)

Similar to sound.Add, but a list can add multiple sounds

~~~lua
local s = {
    ['enzo_engine_idle'] = {
        channel = CHAN_STATIC,
        volume = 1.0,
        level = 80,
        pitch = {95, 110},
        sound = 'vehicles/enzo/idle.wav'
    },
    ['enzo_engine_idle2'] = {
        channel = CHAN_STATIC,
        volume = 1.0,
        level = 80,
        pitch = {95, 110},
        sound = 'vehicles/enzo/idle.wav'
    }
}

QSWEP.AddSoundTbl(s)
~~~

Add two sounds

## QSWEP.AddSoundStr(str)

Add sound, need string variable  
This function allows you to directly copy the sound data txt over

~~~lua
local s = [[
"QSWEP.Ironsighton"
{
	"channel"	    "CHAN_AUTO"
	"volume"	    "0.2"
	"soundlevel"    "SNDLVL_75dB"
	"pitch"	        "PITCH_NORM"

	"wave"          "qtg_weapon_base/ironsight_on.wav"
}

"QSWEP.Ironsightoff"
{
    "channel"       "CHAN_AUTO"
	"volume"        "0.2"
	"soundlevel"    "SNDLVL_75dB"
	"pitch"	        "PITCH_NORM"

	"wave"          "qtg_weapon_base/ironsight_off.wav"
}
]]

QSWEP.AddSoundStr(s)
~~~

Add two sounds

## QSWEP.SendAnim(ent wep,num or str anim)

Much like Weapon: SendWeaponAnim, but this function supports strings

## QSWEP.IsValidAnim(ent wep,num or str anim)

Check if the action exists, (string variables are not supported)

## QSWEP.GetQTGWepList()

Get all of the weapons used qtg weapon base

## QSWEP.GetQTGWep(str wepname,bool = false)

Just like weapons.GetStored and weapons.Get, but this function will only return weapons whose base is qtg weapon base  
If bool is true, return the weapon list directly (not a copy)

## QSWEP.AddKillIcon(num type,...)

Just like killicon.Add, type is the type to add kill icon

## QSWEP.AddKillIconText(str entclass,str killtext)

Add ent kill text  
Like killicon.AddFont

## QSWEP.ResetBonePositions(ent viewmodel)

Just reset bones

## QSWEP.AddWepInit(str id,function)

### This function is not recommended

Weapon initialization will call this hook function

## QSWEP.GetWepInit(str id)

### This function is not recommended

Get weapon initialization hook function

## QSWEP.Effect(string effectName,CEffectData effectData,boolean allowOverride = true,any ignorePredictionOrRecipientFilter = nil)

Just like util.Effect, except that IsFirstTimePredicted is added

## QSWEP.BloodEffect(ent,vec pos)

Display entity blood effects

## QSWEP.GetOwner(ent)

Like Entity:GetOwner  
But if the owner is not found, it will directly return to the entity itself

## QSWEP.CreateEnt(ent self,str entname,ent owner = nil,str model = nil,bool = false,function = nil)

Like ents.Create  
But it will help you deal with some of the information in advance

~~~lua
local e,p = QSWEP.CreateEnt(self,'bananna2',QSWEP.GetOwner(self))

e:SetPos(self:GetPos()+Vector(math.random(-n,n),math.random(-n,n)0))
e:SetAngles(self:GetAngles())

if IsValid(p) then
    p:SetVelocity(p:GetVelocity()+Vector(0,0,200))
end
~~~

## QSWEP.AddRepSound(str sound,str repsound,function)

Replace sound if function returns true

## QSWEP.GetRepSound()

Returns a list of replacement sounds

## QSWEP.GetPlyVM(ent ply)

Just like Player:GetViewModel

## QSWEP.SimpleTimer(num time,... ent,function)

Just like timer.Simple, but added IsFirstTimePredicted

~~~lua
QSWEP.SimpleTimer(1,Entity(1),function(e)
    e:ChatPrint('test')
end)
~~~

You will see test in the input box after one second

~~~lua
local npc
local ply = Entity(1)

if !IsValid(npc) then
    for k,v in pairs(ents.GetAll()) do
        if v:IsNPC() then
            npc = v
        end
    end
end

QSWEP.SimpleTimer(5,ply,npc,function(p,n)
    p:ChatPrint(n:Disposition(p))
end)
~~~

After a second, you will see how npc feels about you in the chat box

## QSWEP.SafeRemove(ent,num removetime = 0)

Just like SafeRemoveEntity

## QSWEP.Remove(ent,num removetime = 0)

Second name of QSWEP.SafeRemove

## table.FullCopy(tab)

Just like table.Copy, but can copy vectors and angles

## QSWEP.AddAmmo(str ammoname,num giveammo = 20,str model = 'models/Items/BoxSRounds.mdl',tbl ammotbl = nil)

Add ammunition quickly, bullet entities will be automatically created after adding

~~~lua
QSWEP.AddAmmo('SMOD Rifle',36,'models/smoditems/box_oicw.mdl')
QSWEP.AddAmmo('SMOD Heavy Rifle',12,'models/smoditems/boxsniperrounds.mdl',{
    dmgtype = bit.bor(DMG_BLAST,DMG_AIRBOAT),
    force = 5000
})
QSWEP.AddAmmo('SMOD Minigun',200,'models/smoditems/boxsniperrounds.mdl',{
    dmgtype = bit.bor(DMG_BLAST,DMG_AIRBOAT),
    force = 5000
})
QSWEP.AddAmmo('SMOD Flare Round',5)
~~~

Add some ammunition

## QSWEP.GetEnum(str enumtype,str enum)

Returns event number

## QSWEP.GetEnumStr(str enumtype,num enum)

Like QSWEP.GetEnum, but returns a string

## QSWEP.IsValidEnum(str enumtype,str enum)

Check if the event number is valid

## QSWEP.AddEnum(str enumtype,str enum,num startnum = nil)

Add event number

~~~lua
local type = 'MeleeHit'

QSWEP.AddEnum(type,'Null',-1)
QSWEP.AddEnum(type,'Cut')
QSWEP.AddEnum(type,'Bullet')
~~~

## Weapon:IsQSWEP()

Returns whether the base used by the weapon is qtg weapon base

## Player:QTG_ALTKeyDown()

Returns whether the player pressed the alt button (+ zoom or + attack3)

## Player:QTG_SetALTKeyDown(bool)

Set whether the player presses the alt button (+ zoom or + attack3)

## Weapon:QTG_CallFunc(str functionname,args = nil)

Just like Weapon:CallOnClient, but this can be used on the server and client, and allows more variables

## Entity:AddNWVar(str type,str name,tab extended = nil)

Just like Entity:NetworkVar, but you don't need to enter the slot

## Entity:SafeRemove(num removetime = 0)

Safely delete the entity, it will be delayed for a few seconds before it is deleted, which can avoid red errors in the console  
QSWEP.SafeRemove function is exactly the same as this function, and it is more secure
You can also use SafeRemoveEntityDelayed, the effect is the same

## Entity:SafeSetParent(ent,num settime = 0)

Delay parenting to avoid console scarlet text
