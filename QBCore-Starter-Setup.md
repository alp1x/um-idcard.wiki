#### qb-inventory or lj-inventory delete this
* https://github.com/qbcore-framework/qb-inventory/blob/main/server/main.lua#L2439
* https://github.com/qbcore-framework/qb-inventory/blob/main/server/main.lua#L2462

#### qb-inventory or lj-inventory replace this
* https://github.com/qbcore-framework/qb-inventory/blob/main/server/main.lua#L2366
* https://github.com/qbcore-framework/qb-inventory/blob/main/server/main.lua#L2373
```lua 
local cardlist = {"id_card", "driver_license", "weaponlicense", "lawyerpass"}
if string.find(table.concat(cardlist, ","), itemData["name"]) then
    exports['um-idcard']:CreateMetaLicense(source, itemData["name"])
    QBCore.Functions.Notify(source, Lang:t("notify.yhg") ..GetPlayerName(id).." "..amount.." "..itemData["name"].. "", "success")
    return
```

> This is just an example to prevent you from making mistakes, do not use this code.
```lua
if itemData then
    local info = {}
    local cardlist = {"id_card", "driver_license", "weaponlicense", "lawyerpass"}

    if string.find(table.concat(cardlist, ","), itemData["name"]) then
        exports['um-idcard']:CreateMetaLicense(source, itemData["name"])
        QBCore.Functions.Notify(source, "Başarılı bir şekilde " ..GetPlayerName(id).." adlı oyuncuya "..amount.." tane "..itemData["name"].. " verildi.", "success")
        return 
    elseif itemData["type"] == "weapon" then
        amount = 1
        info.serie = tostring(QBCore.Shared.RandomInt(2) .. QBCore.Shared.RandomStr(3) .. QBCore.Shared.RandomInt(1) .. QBCore.Shared.RandomStr(2) .. QBCore.Shared.RandomInt(3) .. QBCore.Shared.RandomStr(4))
        info.quality = 100
    elseif itemData["name"] == "harness" then
        info.uses = 20
    elseif itemData["name"] == "markedbills" then
        info.worth = math.random(5000, 10000)
    elseif itemData["name"] == "labkey" then
        info.lab = exports["qb-methlab"]:GenerateRandomLab()
    elseif itemData["name"] == "printerdocument" then
        info.url = "https://cdn.discordapp.com/attachments/870094209783308299/870104331142189126/Logo_-_Display_Picture_-_Stylized_-_Red.png"
    end
```

#### qb-inventory or lj inventory replace this
* https://github.com/qbcore-framework/qb-inventory/blob/main/html/js/app.js#L402
```lua
itemData.info.sex +
```
* https://github.com/qbcore-framework/qb-inventory/blob/main/html/js/app.js#L435
```lua
itemData.info.citizenid +
```

#### qb-multicharacter replace this
* https://github.com/qbcore-framework/qb-multicharacter/blob/main/server/main.lua#L120
* https://github.com/qbcore-framework/qb-multicharacter/blob/main/server/main.lua#L126
```lua 
exports['um-idcard']:CreateMetaLicense(src, {'id_card','driver_license'})
```

#### qb-cityhall replace this
* https://github.com/qbcore-framework/qb-cityhall/blob/main/server/main.lua#L23
```lua 
local function giveStarterItems()
    local Player = QBCore.Functions.GetPlayer(source)
    if not Player then return end
    exports['um-idcard']:CreateMetaLicense(source, {'id_card','driver_license'})
end
```
* https://github.com/qbcore-framework/qb-cityhall/blob/main/server/main.lua#L53
```lua
RegisterNetEvent('qb-cityhall:server:requestId', function(item, hall)
    local src = source
    local Player = QBCore.Functions.GetPlayer(src)
    if not Player then return end
    local itemInfo = Config.Cityhalls[hall].licenses[item]
    if not Player.Functions.RemoveMoney("cash", itemInfo.cost) then return TriggerClientEvent('QBCore:Notify', src, ('You don\'t have enough money on you, you need %s cash'):format(itemInfo.cost), 'error') end
    if item == "id_card" then
        exports['um-idcard']:CreateMetaLicense(src, 'id_card')
    elseif item == "driver_license" then
        exports['um-idcard']:CreateMetaLicense(src, 'driver_license')
    elseif item == "weaponlicense" then
        exports['um-idcard']:CreateMetaLicense(src, 'weaponlicense')
    else
        return false -- DropPlayer(src, 'Attempted exploit abuse')
    end
    TriggerClientEvent('inventory:client:ItemBox', src, QBCore.Shared.Items[item], 'add')
end)
```