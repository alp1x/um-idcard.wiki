<sup>thanks to [KevinAlonsoQC](https://github.com/KevinAlonsoQC)</sup>

### Add the item to ox_inventory -> data -> items.lua
```lua
['your_license_name'] = {
          label = 'Your Label License',
          weight = 0,
          stack = false,
          close = true,
          description = "Your Description",
          client = {image = 'customlicense.png'}
	},
```

### example of use in esx_dmvschool server -> main.lua -> line 19 replace for this

Old
```lua
RegisterNetEvent('esx_dmvschool:addLicense')
AddEventHandler('esx_dmvschool:addLicense', function(type)
	local source = source
	local xPlayer = ESX.GetPlayerFromId(source)
	
	TriggerEvent('esx_license:addLicense', source, type, function()
		TriggerEvent('esx_license:getLicenses', source, function(licenses)
			TriggerClientEvent('esx_dmvschool:loadLicenses', source, licenses)
		end)
	end)
end)
```
New

```lua
RegisterNetEvent('esx_dmvschool:addLicense')
AddEventHandler('esx_dmvschool:addLicense', function(type)
	local source = source
	local xPlayer = ESX.GetPlayerFromId(source)
 
	TriggerEvent('esx_license:addLicense', source, type, function()
		TriggerEvent('esx_license:getLicenses', source, function(licenses)
   			--Create the license with the player's data and give the license to the player
   			--note that the license must be created in ox_inventory, otherwise it will fail.
   			exports['um-idcard']:CreateMetaLicense(source, 'driver_license')
			TriggerClientEvent('esx_dmvschool:loadLicenses', source, licenses)
		end)
	end)
end)
```

### example of use in es_extended server -> main.lua -> line 323 add this

## Don't remove nothing, you have add !

Before
```lua
xPlayer.triggerEvent('esx:playerLoaded',
    {
      accounts = xPlayer.getAccounts(), 
      coords = xPlayer.getCoords(), 
      identifier = xPlayer.getIdentifier(), 
      inventory = xPlayer.getInventory(),
      job = xPlayer.getJob(), 
      loadout = xPlayer.getLoadout(), 
      maxWeight = xPlayer.getMaxWeight(), 
      money = xPlayer.getMoney(),
      sex = xPlayer.get("sex") or "m",
      uid = xPlayer.get("uid"),
      dead = false
    }, isNew,
    userData.skin)
```

After
```lua
xPlayer.triggerEvent('esx:playerLoaded',
    {
      accounts = xPlayer.getAccounts(), 
      coords = xPlayer.getCoords(), 
      identifier = xPlayer.getIdentifier(), 
      inventory = xPlayer.getInventory(),
      job = xPlayer.getJob(), 
      loadout = xPlayer.getLoadout(), 
      maxWeight = xPlayer.getMaxWeight(), 
      money = xPlayer.getMoney(),
      sex = xPlayer.get("sex") or "m",
      uid = xPlayer.get("uid"),
      dead = false
    }, isNew,
    userData.skin)

  if isNew then
    exports['um-idcard']:CreateMetaLicense(xPlayer.source, 'id_card')
  end
```

### Giveitem
> dont use /giveitem idcard etc, you can use this 
* https://github.com/alp1x/um-idcard-menu