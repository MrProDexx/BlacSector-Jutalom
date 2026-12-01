# BlackSector Reward — v1.1.0

**ESX Legacy · QBCore · oxmysql · One-time campaign rewards**

BlackSector Reward allows players on a FiveM server to claim one-time money and item rewards through a configurable command. Claims are stored in an SQL database and therefore persist across resource and server restarts.

> [!NOTE]
> This is not a timed daily reward system, an automatic login bonus or a separate inventory item. Players initiate a claim using the reward command. A new campaign can be started by changing the campaign identifier.

## 1. Features and requirements

- ESX Legacy and QBCore support, with automatic or manual framework selection.
- One or more money and item rewards in a single claim.
- License-based or character-based claims per campaign.
- Persistent SQL records with a composite primary key.
- Administrator campaign reset with a confirmation word.
- ACE, ESX group and QBCore permission-based administration.
- Multiple notification providers, including custom integration.
- Server-side reward checks and attempted rollback if delivery fails.

| Resource / system | Requirement |
| --- | --- |
| FiveM / FXServer | Required |
| `oxmysql` and a working MySQL/MariaDB connection | Required |
| `es_extended` | Required in ESX Legacy mode |
| `qb-core` | Required in QBCore mode |
| `ox_inventory` | Optional for item rewards |
| `qb-inventory` | For QB item rewards when ox_inventory is not used |
| ESX inventory | Available for ESX item rewards |
| `v42-notify`, `ox_lib` | Optional notification providers |
| Discord bot, target, NUI | Not required |

Money rewards do not require a separate inventory resource, but the selected framework must be running. Standalone mode is not supported.

## 2. Installation

1. Extract the resource and place the `blacksector_reward` folder inside your server's `resources` directory.
2. Verify your server's database connection and that `oxmysql` is working.
3. Open `blacksector_reward/config.lua` and select the framework, campaign, rewards and inventory if required.
4. Configure administrator permissions and notifications.
5. In `server.cfg`, start the framework and selected integrations before `blacksector_reward`.
6. Start the resource, inspect the server console and test a claim.

### ESX Legacy example

```cfg
ensure oxmysql
ensure es_extended
ensure blacksector_reward
```

```lua
Config.Framework = 'esx'
Config.Inventory = 'esx'
```

If you use ox_inventory, follow its own installation requirements and startup order. Start `ox_inventory` before the reward resource and set `Config.Inventory` to `ox_inventory` or `auto`.

### QBCore example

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

These examples show only the relevant resources. Do not duplicate existing `ensure` entries; the full framework and inventory installation requirements still apply.

### First startup

After successful initialization, the server console prints a message similar to:

```text
[blacksector_reward] Ready | framework: esx | campaign: elso_jutalom
```

If framework detection or SQL table creation fails, claims remain unavailable. Correct the problem and restart the resource.

## 3. Database

During startup, the resource attempts to create the `blacksector_reward_claims` table automatically using `oxmysql`. A manual import is normally unnecessary.

If the database user cannot create tables, import the supplied `database.sql` using a database administrator account with the appropriate privileges. The runtime account also needs the relevant query and data modification privileges; verify that the startup `CREATE TABLE IF NOT EXISTS` statement succeeds. Manually importing the table does not disable that startup statement.

```sql
CREATE TABLE IF NOT EXISTS `blacksector_reward_claims` (
    `campaign` VARCHAR(64) NOT NULL,
    `identifier` VARCHAR(128) NOT NULL,
    `claimed_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (`campaign`, `identifier`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

| Column | Description |
| --- | --- |
| `campaign` | Campaign identifier, up to 64 characters in the SQL schema |
| `identifier` | License or character identifier, up to 128 characters in the SQL schema |
| `claimed_at` | Time when the SQL claim record was inserted |

The Lua code checks identifier lengths in bytes. The primary key is the combination of the campaign and identifier, not the current player server ID. The database contains identifiers that may be associated with individual players, so protect database backups appropriately.

## 4. General configuration

All user-editable settings are located in `config.lua`.

```lua
Config.Locale = 'hu'
Config.Framework = 'auto'
Config.CampaignId = 'elso_jutalom'
Config.Identifier = 'license'
Config.Inventory = 'auto'
```

| Field | Default | Description |
| --- | --- | --- |
| `Config.Locale` | `hu` | `hu` / `en` |
| `Config.Framework` | `auto` | `auto`, `esx`, `qb` |
| `Config.CampaignId` | `elso_jutalom` | Current campaign identifier, 1–64 bytes |
| `Config.Identifier` | `license` | `license` or `character` |
| `Config.Inventory` | `auto` | `auto`, `ox_inventory`, `qb-inventory`, `esx` |

Automatic framework selection gives ESX priority over QBCore. Detection takes place during startup; there is no automatic retry later. Automatic inventory selection prioritizes a running ox_inventory, then a running qb-inventory on QBCore, then the ESX inventory on ESX. Enter inventory names exactly as shown, in lowercase.

### License or character?

| Value | Behavior |
| --- | --- |
| `license` | One claim per Rockstar license per campaign, shared across multiple characters |
| `character` | One claim per character per campaign, using the ESX identifier or QB citizenid |

ESX character-based behavior follows the framework's actual identifier format. License mode does not use IP addresses. An invalid `Config.Identifier` prevents the resource from becoming ready.

> [!IMPORTANT]
> Changing the campaign identifier or identification mode may allow new claims. Do not change identification mode during a live campaign. Reusing an old campaign identifier preserves the effect of its previous claims.

## 5. Configuring rewards

The default package has one active reward: 25,000 in-game currency deposited into the bank account. The item reward example is commented out.

```lua
Config.Rewards = {
    { type = 'money', account = 'bank', amount = 25000 },
    -- { type = 'item', name = 'bread', amount = 2 },
}
```

### Money rewards

```lua
Config.Rewards = {
    { type = 'money', account = 'cash', amount = 5000 },
    { type = 'money', account = 'bank', amount = 25000 },
}
```

| `account` | ESX | QBCore |
| --- | --- | --- |
| `cash` | Yes | Yes |
| `bank` | Yes | Yes |
| `black_money` | Yes, if the account exists | No |

The `black_money` account is ESX-specific and is treated as an invalid reward in QB mode. Custom money accounts are not supported by the current code.

### Item rewards and mixed reward bundles

```lua
Config.Rewards = {
    { type = 'money', account = 'bank', amount = 25000 },
    { type = 'item', name = 'bread', amount = 2 },
    { type = 'item', name = 'water', amount = 3 },
}
```

| Field | Description |
| --- | --- |
| `type` | `money` or `item` |
| `account` | Required for money rewards only |
| `name` | Identifier of an existing inventory item |
| `amount` | Positive integer; use a number, not a string |

The `bread` and `water` item names are examples. They can only be used if items with those identifiers exist in your inventory. The resource does not create item definitions or inventory images. Item names may contain letters, numbers, underscores and hyphens. At least one reward is required.

### Inventory checks

| Backend | Validation and delivery |
| --- | --- |
| ox_inventory | `Items`, `CanCarryItem`, `AddItem`, `RemoveItem` |
| ESX | `getInventoryItem`, `canCarryItem` if available, `addInventoryItem`, `removeInventoryItem` |
| qb-inventory | QB Shared item registry, `AddItem`, `RemoveItem` |

On QB, the preliminary check validates that an item exists rather than checking total inventory capacity. Actual delivery depends on the inventory's return value. The combined capacity requirement of multiple items is not checked in a single transaction beforehand. The resource attempts a rollback if delivery fails.

## 6. Campaigns and commands

```lua
Config.Commands = {
    Claim = 'jutalom',
    Reset = 'jutalomreset'
}
Config.ResetConfirmation = 'IGEN'
```

| Command | Who can use it? | Function |
| --- | --- | --- |
| `/jutalom` | Player | Claim the current campaign reward |
| `/jutalomreset IGEN` | Authorized administrator | Delete all SQL claim records for the current campaign |
| `jutalomreset IGEN` | Server console | Perform the same campaign reset |

Enter command names in the config without the `/` prefix. The confirmation word is case-sensitive. The player claim command cannot be used from the server console. A reset waits for active claims to finish and blocks new claims while it is in progress.

### Starting a new campaign

```lua
Config.CampaignId = 'christmas_2026'
```

Configure the new rewards, save the config and restart the resource. Previous campaign records remain in the database. Changing the reward amount alone does not make the same campaign claimable again.

> [!WARNING]
> A reset deletes every player's claim record for the current campaign. It does not remove previously granted money or items, so eligible players will be able to claim the reward again. Only use it intentionally on a live server. No individual player reset command is provided.

## 7. Administrator permissions

```lua
Config.Admin = {
    AcePermissions = { 'blacksector_reward.admin' },
    ESXGroups = { 'superadmin', 'admin' },
    QBPermissions = { 'god', 'admin' }
}
```

| Field | Permission check |
| --- | --- |
| `AcePermissions` | `IsPlayerAceAllowed` |
| `ESXGroups` | `xPlayer.getGroup()` |
| `QBPermissions` | `QB.Functions.HasPermission()` |

Permissions are alternatives: a single matching ACE or permission in the active framework is sufficient. The server console is automatically authorized.

ACE example for `server.cfg`:

```cfg
add_ace group.admin blacksector_reward.admin allow
```

The administrator must already belong to the relevant principal. This line alone does not assign an admin rank to a player. Edit the appropriate lists to use custom rank names. If you want ACE-only administration, set the ESX and QB lists to empty tables.

## 8. Notifications and language

```lua
Config.Notify = {
    Provider = 'auto',
    Title = '',
    Duration = 5000,
    Custom = function(message, notifyType, duration, title)
        -- Insert your own notification call here.
    end
}
```

| Provider | Integration |
| --- | --- |
| `auto` | v42 → ox_lib → ESX → QB → GTA |
| `v42` | `exports['v42-notify']:notify(...)` |
| `ox_lib` | `ox_lib:notify` client event |
| `esx` | `ESX.ShowNotification(...)` |
| `qb` | `QB.Functions.Notify(...)` |
| `gta` | Native GTA notification |
| `custom` | `Config.Notify.Custom` |

`Duration` is expressed in milliseconds. `Title` is displayed only by providers that use it, such as ox_lib. Notification types are `inform`, `success` and `error`; v42 receives `info` instead of `inform`, while QB receives `primary`. The v42 export is lowercase `notify`. If an explicitly selected provider is unavailable or throws a Lua error, the resource falls back to native GTA notifications; auto mode tries the next provider. A provider that accepts the call but fails to display a notification may not be detected as a failure.

### Custom notification example

```lua
Config.Notify.Provider = 'custom'
Config.Notify.Custom = function(message, notifyType, duration, title)
    exports['your_notify']:Notify(message, notifyType, duration)
end
```

This is illustrative: adapt the resource name and export signature to your notification system. The default custom function returns `false`, triggering native GTA notification fallback.

### Editing text and translating the resource

Set `Config.Locale = 'en'` for English or `Config.Locale = 'hu'` for Hungarian. Edit `locales/en.lua` and `locales/hu.lua` for player notifications and console logs. Unknown languages and missing keys fall back to English. An empty `Config.Notify.Title` uses the localized `Title`. Commands and the confirmation word are configured separately.

| Key | Description |
| --- | --- |
| `Claimed` | Reward successfully claimed |
| `AlreadyClaimed` | Reward already claimed |
| `Processing` | Claim currently being processed |
| `Unavailable` | System unavailable or internal failure |
| `InvalidReward` | Invalid reward configuration |
| `DeliveryFailed` | Reward delivery failed |
| `ManualReview` | Manual administrator review required |
| `NoPermission` | Administrator permission denied |
| `ResetUsage` | Confirmation instructions, two `%s` placeholders |
| `ResetDone` | Successful reset, one `%s` placeholder |
| `ResetFailed` | SQL deletion failure |
| `ResetInProgress` | Reset currently in progress |
| `ConsoleOnly` | Claim command must be used in-game |

To use English commands as well, optionally set `Config.Commands.Claim = 'reward'`, `Config.Commands.Reset = 'rewardreset'`, and `Config.ResetConfirmation = 'YES'`. The reset command then becomes `/rewardreset YES`.

When translating, preserve the two `%s` formatting placeholders in `ResetUsage` and the single `%s` in `ResetDone`.

## 9. Claim process and security

1. The server checks initialization, ongoing resets, the player and their identifier.
2. A temporary in-memory lock is acquired for that identifier.
3. The server validates the rewards and inventory requirements.
4. `INSERT IGNORE` attempts to reserve the campaign/identifier pair. The SQL primary key prevents duplicate records.
5. The server checks that the player is still present and has the expected identifier, then delivers the configured rewards.
6. If delivery fails, the resource attempts to reverse earlier deliveries. After an unambiguous delivery failure and successful rollback, it attempts to delete the SQL reservation; if delivery throws an exception or rollback fails, the record is retained and administrator review is required.
7. The player is notified and the in-memory lock is released.

> [!WARNING]
> SQL and framework/inventory operations do not form a shared atomic transaction. A server shutdown, unexpected inventory failure or failed rollback can leave a claim record with incomplete rewards. Determining successful delivery also depends on the external APIs' return values. Do not reset the entire campaign before investigating a failed individual claim.

The system does not accept reward amounts or item lists from the client. Reward values come from the server-loaded configuration. The config is a shared file, so do not store confidential tokens or keys there.

## 10. Developer interfaces

Version 1.1.0 does not define a public reward export, a server-side network claim event or a framework callback. Reward claims are handled by the registered server command.

Internal client notification event:

```lua
TriggerClientEvent('blacksector_reward:notify', playerId, 'Operation successful!', 'success')
```

This only displays a notification. It does not grant rewards, create SQL records or act as a permission interface. `playerId` must be a valid server ID. This is a server-side example.

The external inventory and framework exports are integrations used by the resource, not exports provided by BlackSector Reward. There is no supported public programmatic reward-granting API.

## 11. Testing guide

Use a test environment and low-value rewards to verify the following:

1. First `/jutalom`: the configured money and items are received.
2. Second `/jutalom`: no additional reward is granted in the same campaign.
3. Reconnecting and restarting the resource do not clear the claim restriction.
4. In license mode, multiple characters share the claim; in character mode, different identifiers/citizenids can claim separately.
5. With a full inventory or an invalid item, check the error notification, account balances and SQL record.
6. An unauthorized reset must not delete records, and an incorrect confirmation must not trigger a reset.
7. In a test campaign, an authorized reset makes the reward claimable again.

If you renamed the commands, use the configured command names in these tests.

## 12. Troubleshooting

| Problem | What to check |
| --- | --- |
| System unavailable | Framework startup order, oxmysql, SQL errors, campaign identifier length |
| Reward already claimed | Current campaign and stored identifier, SQL claim records |
| Invalid reward configuration | `type`, `account`, `name`, positive integer `amount`, non-empty reward list |
| Item not received | Inventory backend, item existence, available capacity, API compatibility |
| Administrator reset denied | ACE, ESX group or QB permission list |
| Reset does not execute | Exact confirmation word, active claims, SQL errors |
| No notification | Whether the provider is running and the custom function is implemented |
| Partial reward | Console warnings, player inventory, money accounts and manual reconciliation of the SQL record |

The presence of an SQL claim record alone does not prove that every reward was delivered successfully. Inspect the server log and the affected player's state.

## 13. File structure and Asset Escrow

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

The `locales/` directory contains both translations; `shared/locale.lua` resolves translated strings.

| File | Purpose |
| --- | --- |
| `fxmanifest.lua` | Resource metadata, load order and oxmysql dependency |
| `config.lua` | Shared configuration, rewards, permissions and language selection |
| `database.sql` | Manual SQL table creation |
| `client/main.lua` | Notification display |
| `server/main.lua` | Claims, reward delivery, SQL and administrator reset |

The manifest lists `config.lua`, `locales/en.lua` and `locales/hu.lua` under `escrow_ignore`. README and SQL files are documentation/installation files. The main Lua files are prepared for Cfx Asset Escrow protection. Actual protection is applied through the Cfx Portal; the source ZIP itself is not encrypted.

## 14. Updating

Back up `config.lua` and the SQL claim records before updating. Transfer your existing settings into the new version's configuration. Do not delete the `blacksector_reward_claims` table if you want to preserve previous claims. Allow active reward deliveries to finish before restarting the resource.

```cfg
restart blacksector_reward
```

### Migrating from the previous MR version

> [!IMPORTANT]
> Stop the old resource after active deliveries complete and back up the database. Before starting the new resource for the first time, run `migration_from_v1.sql` if the old `mr_jutalom_claims` table exists and the new table does not. This renames the table and preserves records. If both tables already exist, have a database administrator merge the records (deduplicate campaign/identifier pairs) before enabling claims. Do not run migration on a fresh installation.

Replace `ensure mr_jutalom` with `ensure blacksector_reward`, update ACE grants to `blacksector_reward.admin` and change custom notification integrations to `blacksector_reward:notify`. Preserve the campaign ID and identifier mode. Never run both resources simultaneously.

> [!NOTE]
> This documentation is based on the updated BlackSector Reward v1.1.0 source code. No live FiveM, database or inventory integration tests were performed. The two locales and safety fixes are part of v1.1.0.

<!-- blacksector:rich-format-v1 -->
