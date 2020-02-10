# Weapon state

## Get state

You can use weapon.GetState to get the state

~~~lua
hook.Add('QTG_PrimaryAttack','hookid',function(w)
    if w:GetState('zoom') then
        print('wep is zoom')

        w:SetState('idle')
    end
end)
~~~

You can also use hooks to get status

~~~lua
hook.Add('QTG_OnSetState','hookid',function(w,s)
    if s == 'zoom' then
        print('wep is zoom')

        return 'idle'
    end
end)
~~~

## Set state

You can use weapon.SetState to set the state

~~~lua
hook.Add('QTG_PrimaryAttack','hookid',function(w)
    w:SetState('zoom')
end)
~~~

## Add state

You can add status using QSWEP.AddEnum function

~~~lua
QSWEP.AddEnum('state','customstate')

hook.Add('QTG_PrimaryAttack','hookid',function(w)
    w:SetState('customstate')
end)
~~~

## All state (All lowercase)

idle  
deploy  
deploycustom  
holster  
holstercustom  
holsterfinish  
zoom  
run  
reload  
reloadcustom  
push  
pin  
togglesilencer  
