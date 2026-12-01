# BlackSector Reward — v1.1.0

**ESX Legacy · QBCore · oxmysql · Egyszeri kampányjutalmak**

Az BlackSector Reward segítségével a FiveM szerver játékosai egy konfigurálható paranccsal egyszeri pénz- és tárgyjutalmakat igényelhetnek. Az igényléseket SQL-adatbázis tárolja, így azok a resource vagy a szerver újraindítása után is megmaradnak.

> [!NOTE]
> A rendszer nem időzített napi jutalom, nem automatikus belépési bónusz és nem külön inventory item. A játékos a jutalomparanccsal kezdeményezi az igénylést. Új kampány indítható a kampányazonosító módosításával.

## 1. Funkciók és követelmények

- ESX Legacy és QBCore támogatás, automatikus vagy kézi framework-választással.
- Egy vagy több pénz- és tárgyjutalom egyetlen igényléssel.
- License- vagy karakteralapú igénylés kampányonként.
- Tartós SQL-nyilvántartás, összetett egyedi elsődleges kulccsal.
- Adminisztrátori kampánynullázás megerősítő szóval.
- ACE, ESX group és QBCore permission alapú adminjogok.
- Többféle értesítőrendszer, saját notify integrációval.
- Szerveroldali jutalomellenőrzés és hiba esetén visszavonási kísérlet.

| Resource / rendszer | Követelmény |
| --- | --- |
| FiveM / FXServer | Kötelező |
| `oxmysql` és működő MySQL/MariaDB kapcsolat | Kötelező |
| `es_extended` | ESX Legacy módban kötelező |
| `qb-core` | QBCore módban kötelező |
| `ox_inventory` | Opcionális tárgyjutalmakhoz |
| `qb-inventory` | QB tárgyjutalmakhoz, ha nem ox_inventory használatos |
| ESX inventory | ESX tárgyjutalmakhoz választható |
| `v42-notify`, `ox_lib` | Opcionális értesítők |
| Discord bot, target, NUI | Nem szükséges |

Pénzjutalomhoz nem szükséges külön inventory resource, de a választott frameworknek működnie kell. Standalone mód nincs.

## 2. Telepítés

1. Csomagold ki a resource-t, és helyezd az `blacksector_reward` mappát a szerver `resources` könyvtárába.
2. Ellenőrizd a szerver adatbázis-kapcsolatát és az `oxmysql` működését.
3. Nyisd meg az `blacksector_reward/config.lua` fájlt, válaszd ki a frameworköt, a kampányt, a jutalmakat és szükség esetén az inventoryt.
4. Állítsd be az adminisztrátori jogosultságokat és az értesítéseket.
5. A `server.cfg` fájlban a framework és a választott integrációk az `blacksector_reward` előtt induljanak.
6. Indítsd el a resource-t, ellenőrizd a szerverkonzolt, majd teszteld az igénylést.

### ESX Legacy példa

```cfg
ensure oxmysql
ensure es_extended
ensure blacksector_reward
```

```lua
Config.Framework = 'esx'
Config.Inventory = 'esx'
```

Ha ox_inventoryt használsz, annak saját követelményeit és indítási sorrendjét is tartsd be; az `ox_inventory` a jutalomrendszer előtt induljon, a `Config.Inventory` pedig legyen `ox_inventory` vagy `auto`.

### QBCore példa

```cfg
ensure oxmysql
ensure qb-core
ensure qb-inventory
ensure blacksector_reward
```

```lua
Config.Framework = 'qb'
Config.Inventory = 'qb-inventory'
```

A példák csak az érintett resource-okat mutatják. A már meglévő `ensure` sorokat ne duplikáld; a teljes framework és inventory saját telepítési követelményei továbbra is érvényesek.

### Első indítás

A szerverkonzol sikeres inicializáláskor a következőhöz hasonló üzenetet ír:

```text
[blacksector_reward] Készen áll | framework: esx | kampány: elso_jutalom
```

Ha a framework felismerése vagy az SQL-tábla létrehozása sikertelen, az igénylések nem válnak elérhetővé. A hiba javítása után indítsd újra a resource-t.

## 3. Adatbázis

A script az `oxmysql` segítségével induláskor automatikusan megpróbálja létrehozni a `blacksector_reward_claims` táblát. Normál esetben nincs szükség kézi importra.

Ha az adatbázis-felhasználó nem hozhat létre táblát, megfelelő jogosultságú adatbázis-adminisztrátorként importáld a mellékelt `database.sql` fájlt. A resource futásához a megfelelő lekérdezési és módosítási jogosultságok is szükségesek; ellenőrizd, hogy az induláskori `CREATE TABLE IF NOT EXISTS` utasítás nem hibázik. A kézi import nem kapcsolja ki ezt az utasítást.

```sql
CREATE TABLE IF NOT EXISTS `blacksector_reward_claims` (
    `campaign` VARCHAR(64) NOT NULL,
    `identifier` VARCHAR(128) NOT NULL,
    `claimed_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (`campaign`, `identifier`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

| Oszlop | Jelentés |
| --- | --- |
| `campaign` | Kampányazonosító, legfeljebb 64 karakter az SQL-sémában |
| `identifier` | License vagy karakterazonosító, legfeljebb 128 karakter az SQL-sémában |
| `claimed_at` | Az SQL-igénylés rögzítésének időpontja |

A kód az azonosítók hosszát Lua bájthossz alapján ellenőrzi. Az elsődleges kulcs a kampány és az azonosító együttese, nem az aktuális játékos ID. Az adatbázisban személyhez kapcsolható azonosítók vannak, ezért a mentéseket megfelelően védd.

## 4. Alapkonfiguráció

Minden felhasználói beállítás a `config.lua` fájlban található.

```lua
Config.Locale = 'hu'
Config.Framework = 'auto'
Config.CampaignId = 'elso_jutalom'
Config.Identifier = 'license'
Config.Inventory = 'auto'
```

| Mező | Alapérték | Jelentés |
| --- | --- | --- |
| `Config.Locale` | `hu` | `hu` / `en` |
| `Config.Framework` | `auto` | `auto`, `esx`, `qb` |
| `Config.CampaignId` | `elso_jutalom` | Az aktuális kampány azonosítója, 1–64 bájt |
| `Config.Identifier` | `license` | `license` vagy `character` |
| `Config.Inventory` | `auto` | `auto`, `ox_inventory`, `qb-inventory`, `esx` |

Automatikus framework-választásnál az ESX elsőbbséget élvez a QBCore-ral szemben. A felismerés induláskor történik, nincs automatikus későbbi újrapróbálkozás. Inventory auto módban a sorrend: futó ox_inventory, QBCore esetén futó qb-inventory, végül ESX esetén ESX inventory. Az inventory nevét pontosan, kisbetűvel add meg.

### License vagy karakter?

| Érték | Működés |
| --- | --- |
| `license` | Egy Rockstar license egy kampányban egyszer igényelhet, több karakter esetén is |
| `character` | ESX identifier vagy QB citizenid alapján egy karakter egy kampányban egyszer igényelhet |

Az ESX karakteralapú működés a framework tényleges identifier-formátumát követi. A `license` mód nem IP-cím alapján működik. Érvénytelen azonosítási mód esetén a rendszer nem indul el.

> [!IMPORTANT]
> A kampányazonosító vagy az azonosítás módjának megváltoztatása új igénylési lehetőséget adhat. Éles kampány közben ne válts azonosítási módot. Régi kampányazonosító újbóli használatakor a korábbi igénylések továbbra is érvényesek.

## 5. Jutalmak konfigurálása

Az alapcsomagban egy aktív banki jutalom van: 25 000 játékbeli pénz. A tárgyjutalom példa ki van kommentelve.

```lua
Config.Rewards = {
    { type = 'money', account = 'bank', amount = 25000 },
    -- { type = 'item', name = 'bread', amount = 2 },
}
```

### Pénzjutalmak

```lua
Config.Rewards = {
    { type = 'money', account = 'cash', amount = 5000 },
    { type = 'money', account = 'bank', amount = 25000 },
}
```

| `account` | ESX | QBCore |
| --- | --- | --- |
| `cash` | Igen | Igen |
| `bank` | Igen | Igen |
| `black_money` | Igen, ha létezik a számla | Nem |

A `black_money` ESX-specifikus, ezért QB módban hibás jutalomnak minősül. Egyedi pénzszámlák a jelenlegi kódban nem támogatottak.

### Tárgyjutalmak és vegyes csomag

```lua
Config.Rewards = {
    { type = 'money', account = 'bank', amount = 25000 },
    { type = 'item', name = 'bread', amount = 2 },
    { type = 'item', name = 'water', amount = 3 },
}
```

| Mező | Jelentés |
| --- | --- |
| `type` | `money` vagy `item` |
| `account` | Csak pénzjutalomnál szükséges |
| `name` | Az inventoryban már létező tárgy azonosítója |
| `amount` | Pozitív egész szám; ne szövegként add meg |

A `bread` és `water` példák; csak akkor használhatók, ha ilyen azonosítóval léteznek a saját inventorydban. A script nem hoz létre itemdefiníciókat vagy inventory képeket. A tárgynév betűket, számokat, aláhúzást és kötőjelet tartalmazhat. Legalább egy jutalom szükséges.

### Inventory ellenőrzés

| Backend | Ellenőrzés és átadás |
| --- | --- |
| ox_inventory | `Items`, `CanCarryItem`, `AddItem`, `RemoveItem` |
| ESX | `getInventoryItem`, elérhetőség esetén `canCarryItem`, `addInventoryItem`, `removeInventoryItem` |
| qb-inventory | QB Shared itemlista, `AddItem`, `RemoveItem` |

QB esetén az előzetes ellenőrzés az item létezését vizsgálja, nem a teljes táska kapacitását. A tényleges átadás az inventory visszatérési értékétől függ. Több tárgy együttes kapacitásigénye nincs előre egyetlen tranzakcióban ellenőrizve. Hiba esetén a script visszavonási kísérletet végez.

## 6. Kampányok és parancsok

```lua
Config.Commands = {
    Claim = 'jutalom',
    Reset = 'jutalomreset'
}
Config.ResetConfirmation = 'IGEN'
```

| Parancs | Ki használhatja? | Funkció |
| --- | --- | --- |
| `/jutalom` | Játékos | Az aktuális kampány jutalmának igénylése |
| `/jutalomreset IGEN` | Jogosult admin | Az aktuális kampány minden SQL-igénylésének törlése |
| `jutalomreset IGEN` | Szerverkonzol | Ugyanaz a kampánynullázás |

A configban a parancsneveket `/` nélkül add meg. A megerősítő szó kis- és nagybetűérzékeny. A játékos jutalomparancsa nem futtatható szerverkonzolból. A reset megvárja a már folyamatban lévő igényléseket, és közben blokkolja az újakat.

### Új kampány indítása

```lua
Config.CampaignId = 'karacsony_2026'
```

Állítsd be az új jutalmakat, mentsd a configot, majd indítsd újra a resource-t. A korábbi kampányok rekordjai megmaradnak. A jutalom összegének önmagában történő módosítása nem teszi újra igényelhetővé ugyanazt a kampányt.

> [!WARNING]
> A reset minden játékos igénylési rekordját törli az aktuális kampányban. A már kiosztott pénzt és tárgyakat nem veszi vissza, így minden jogosult játékos ismét igényelheti a jutalmat. Éles szerveren csak szándékosan használd. Nincs külön játékosonkénti reset parancs.

## 7. Adminisztrátori jogosultságok

```lua
Config.Admin = {
    AcePermissions = { 'blacksector_reward.admin' },
    ESXGroups = { 'superadmin', 'admin' },
    QBPermissions = { 'god', 'admin' }
}
```

| Mező | Ellenőrzés |
| --- | --- |
| `AcePermissions` | `IsPlayerAceAllowed` |
| `ESXGroups` | `xPlayer.getGroup()` |
| `QBPermissions` | `QB.Functions.HasPermission()` |

A jogosultságok vagylagosak: egyetlen megfelelő ACE vagy a használt framework megfelelő rangja elegendő. A szerverkonzol automatikusan jogosult.

ACE példa a `server.cfg` fájlban:

```cfg
add_ace group.admin blacksector_reward.admin allow
```

Az adminnak már a megfelelő principalhoz kell tartoznia. Ez a sor önmagában nem ad adminrangot a játékosnak. Saját rangnevekhez módosítsd a megfelelő listát. Ha kizárólag ACE-t szeretnél használni, az ESX és QB listákat üres táblára állíthatod.

## 8. Értesítések és nyelv

```lua
Config.Notify = {
    Provider = 'auto',
    Title = '',
    Duration = 5000,
    Custom = function(message, notifyType, duration, title)
        -- Ide kerülhet a saját értesítő hívása.
    end
}
```

| Provider | Integráció |
| --- | --- |
| `auto` | v42 → ox_lib → ESX → QB → GTA |
| `v42` | `exports['v42-notify']:notify(...)` |
| `ox_lib` | `ox_lib:notify` kliens event |
| `esx` | `ESX.ShowNotification(...)` |
| `qb` | `QB.Functions.Notify(...)` |
| `gta` | GTA natív értesítés |
| `custom` | `Config.Notify.Custom` |

A `Duration` ezredmásodpercben értendő. A `Title` csak az azt használó providereknél jelenik meg (például ox_lib). A típusok `inform`, `success`, `error`; a v42 az `inform` helyett `info`, QB pedig `primary` értéket kap. A v42 export neve kisbetűs `notify`. Ha a kiválasztott provider nem elérhető vagy Lua hibát dob, a kód GTA natív értesítésre vált; auto módban a következő providert próbálja. Egy sikeresen meghívott, de nem megjelenítő provider nem feltétlenül észlelhető hibaként.

### Saját notify példa

```lua
Config.Notify.Provider = 'custom'
Config.Notify.Custom = function(message, notifyType, duration, title)
    exports['sajat_notify']:Notify(message, notifyType, duration)
end
```

Ez illusztráció: a resource nevét és az export aláírását a saját notify rendszeredhez igazítsd. Az alap custom függvény `false` értéket ad, ezért a natív GTA-értesítésre vált.

### Feliratok módosítása

A `config.lua` fájlban állítsd be a nyelvet:

```lua
Config.Locale = 'hu' -- magyar
-- Config.Locale = 'en' -- angol
```

A játékos- és konzolüzenetek a `locales/hu.lua`, illetve `locales/en.lua` fájlban szerkeszthetők. Ismeretlen nyelv vagy hiányzó fordítás esetén az angol szöveg a tartalék. Üres `Config.Notify.Title` esetén a fordított `Title` jelenik meg. A parancsnevek és a megerősítő szó külön konfigurálhatók.

| Kulcs | Jelentés |
| --- | --- |
| `Claimed` | Sikeres jutalomigénylés |
| `AlreadyClaimed` | Már igényelt jutalom |
| `Processing` | Folyamatban lévő igénylés |
| `Unavailable` | Nem elérhető rendszer vagy belső hiba |
| `InvalidReward` | Hibás jutalombeállítás |
| `DeliveryFailed` | Sikertelen átadás |
| `ManualReview` | Manuális adminellenőrzés szükséges |
| `NoPermission` | Nincs adminjog |
| `ResetUsage` | Megerősítési útmutató, két `%s` helyőrző |
| `ResetDone` | Sikeres törlés, egy `%s` helyőrző |
| `ResetFailed` | SQL-törlési hiba |
| `ResetInProgress` | Nullázás folyamatban |
| `ConsoleOnly` | A jutalomparancs csak játékban használható |

Fordításkor a `ResetUsage` két `%s` és a `ResetDone` egy `%s` formázási helyőrzőjét tartsd meg.

## 9. Igénylési folyamat és biztonság

1. A szerver ellenőrzi az inicializálást, az aktív resetet, a játékost és az azonosítóját.
2. Az azonosítóhoz ideiglenes memóriabeli zárolás jön létre.
3. A szerver ellenőrzi a jutalmakat és az inventory feltételeit.
4. Az `INSERT IGNORE` megpróbálja lefoglalni a kampány/azonosító párt. Az SQL elsődleges kulcs blokkolja a duplikált rekordot.
5. A szerver ellenőrzi, hogy a játékos még jelen van-e, és a megfelelő azonosítóhoz tartozik-e, majd átadja a konfigurált jutalmakat.
6. Sikertelen átadásnál megpróbálja visszavonni a korábban átadott jutalmakat. Egyértelmű sikertelenség és sikeres visszavonás esetén törölni próbálja az SQL-foglalást; kivétel vagy sikertelen visszavonás esetén a rekord megmarad, és adminisztrátori ellenőrzés szükséges.
7. A játékos értesítést kap, és a memóriabeli zárolás felszabadul.

> [!WARNING]
> Az SQL és a framework/inventory műveletek nem alkotnak közös atomi tranzakciót. Szerverleállás, váratlan inventory-hiba vagy sikertelen visszavonás esetén maradhat igénylési rekord hiányos jutalommal. Az átadás sikerességének megállapítása függ a külső API-k visszatérési értékeitől is. Manuális ellenőrzés előtt ne nullázd az egész kampányt.

A rendszer nem fogad el a klienstől jutalomösszeget vagy tárgylistát. A jutalom értékei a szerveroldalon betöltött configból származnak. A config shared fájl, így ne helyezz bele bizalmas kulcsokat vagy tokeneket.

## 10. Fejlesztői interfészek

A v1.1.0 nem definiál nyilvános reward exportot, szerveroldali hálózati igénylési eventet vagy framework callbacket. A jutalomosztást a regisztrált szerveroldali parancs kezeli.

A belső kliensoldali értesítő event:

```lua
TriggerClientEvent('blacksector_reward:notify', playerId, 'Sikeres művelet!', 'success')
```

Ez kizárólag az értesítést jeleníti meg, nem ad jutalmat, nem hoz létre SQL-rekordot, és nem jogosultsági interfész. A `playerId` érvényes szerver ID legyen. A hívás szerveroldali példa.

A külső inventory és framework exportok a resource integrációi, nem az BlackSector Reward saját exportjai. Nincs támogatott publikus programozott jutalomosztási API.

## 11. Tesztelési útmutató

Tesztkörnyezetben, kis értékű jutalommal ellenőrizd:

1. Első `/jutalom`: a konfigurált pénz és tárgy megérkezik.
2. Második `/jutalom`: nem jár új jutalom ugyanabban a kampányban.
3. Újracsatlakozás és resource restart után is megmarad a tiltás.
4. License módban több karakter közös igényléssel rendelkezik; karakter módban az eltérő identifier/citizenid külön kezelhető.
5. Teli inventory vagy nem létező tárgy esetén ellenőrizd a hibaüzenetet, az egyenleget és az SQL-rekordot.
6. Jogosulatlan reset nem törölhet rekordot; helytelen megerősítés nem indíthat törlést.
7. Tesztkampányon a jogosult reset után újra igényelhető a jutalom.

## 12. Hibakeresés

| Probléma | Ellenőrizendő |
| --- | --- |
| Nem elérhető a rendszer | Framework indítási sorrendje, oxmysql, SQL-hibák, kampányazonosító hossza |
| Már igényelt jutalom | Aktuális kampány és tárolt azonosító, SQL-nyilvántartás |
| Hibás jutalombeállítás | `type`, `account`, `name`, pozitív egész `amount`, nem üres jutalomlista |
| Nem érkezik tárgy | Inventory backend, item létezése, szabad kapacitás, API-kompatibilitás |
| Admin reset megtagadva | ACE, ESX group vagy QB permission lista |
| Reset nem fut le | Pontos megerősítő szó, aktív igénylések, SQL-hibák |
| Nincs notify | Provider elindult-e, custom függvény kitöltve van-e |
| Részleges jutalom | Konzol figyelmeztetései, játékos inventoryja, pénzszámlái és SQL-rekord kézi egyeztetése |

Az igénylési rekord megléte önmagában nem bizonyítja, hogy minden jutalom sikeresen megérkezett. Vizsgáld meg a szerver logját és az érintett játékos állapotát.

## 13. Fájlstruktúra és Asset Escrow

```text
blacksector_reward/
├── fxmanifest.lua
├── config.lua
├── database.sql
├── migration_from_v1.sql
├── locales/
│   ├── en.lua
│   └── hu.lua
├── shared/
│   └── locale.lua
├── README_HU.md
├── README_EN.md
├── client/
│   └── main.lua
└── server/
    └── main.lua
```

A `locales/` mappában a két fordítás, a `shared/locale.lua` fájlban a nyelvfeloldó található.

| Fájl | Funkció |
| --- | --- |
| `fxmanifest.lua` | Resource metaadatok, betöltési sorrend, oxmysql függőség |
| `config.lua` | Shared konfiguráció, jutalmak, jogosultságok, nyelvválasztás |
| `database.sql` | SQL-tábla kézi létrehozásához |
| `client/main.lua` | Értesítések megjelenítése |
| `server/main.lua` | Igénylés, jutalomátadás, SQL, admin reset |

A manifest `escrow_ignore` listájában a `config.lua`, `locales/hu.lua` és `locales/en.lua` szerepel. A README és SQL fájlok dokumentációs/telepítési fájlok. A fő Lua-fájlok Cfx Asset Escrow-védelemre előkészítettek. A tényleges védelem a Cfx Portalon történik; a forrás ZIP önmagában nem titkosított.

## 14. Frissítés

Frissítés előtt mentsd el a `config.lua` fájlt és az SQL-nyilvántartást. Az új verzió konfigurációjába vezesd át saját értékeidet. Ne töröld a `blacksector_reward_claims` táblát, ha meg szeretnéd őrizni a korábbi igényléseket. A resource újraindítása előtt várd meg a folyamatban lévő jutalomosztásokat.

```cfg
restart blacksector_reward
```

### Átállás az előző, MR nevű verzióról

> [!IMPORTANT]
> Állítsd le a régi resource-t, várd meg az aktív jutalmak átadását és készíts SQL-mentést. Az új resource első indítása előtt futtasd a `migration_from_v1.sql` fájlt, ha a régi `mr_jutalom_claims` tábla létezik, az új pedig még nem. Ez átnevezi a táblát, és megőrzi a rekordokat. Ha mindkét tábla már létezik, adatbázis-adminisztrátorral egyesítsd a rekordokat (azonos kampány/azonosító párokat csak egyszer), mielőtt engedélyezed a jutalomigénylést. Friss telepítésnél ne futtasd a migrációt.

Cseréld a régi `ensure mr_jutalom` sort `ensure blacksector_reward` értékre, az ACE-jogosultságot `blacksector_reward.admin` névre és a saját integrációkban az értesítő eventet `blacksector_reward:notify` névre. A kampányazonosítót és az azonosítási módot őrizd meg. Ne indítsd egyszerre mindkét resource-t.

> [!NOTE]
> Ez a dokumentáció a frissített BlackSector Reward v1.1.0 forráskódján alapul. Élő FiveM-, adatbázis- és inventory-integrációs tesztet nem végeztünk. A két nyelv és a biztonsági javítások a v1.1.0 részei.

<!-- blacksector:rich-format-v1 -->
