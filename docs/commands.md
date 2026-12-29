---
updated: 2026-12-29
---

# Commands

Every in-game command on uaRO, grouped by what it does. Type `@commands` in game to list the commands available to you, and `@help <command>` for details on one.

## System Commands

- `@rates`

    Displays the server rates.

    **Output in-game Example:**

    ![Rates Output](img/@rates-output.png)

- `@time`

    Displays the local server time, along with day/night information.

    **Output in-game Example:**

    ![Time Output](img/@time-output.png)

- `@uptime`

    Show server uptime since last map server restart.

    **Output in-game Example:**

    ![Uptime Output](img/@uptime-output.png)

- `@refresh`

    Synchronizes the player's position on the client with the one stored on the server.

- `!vsync`

    Enable limit of FPS equal 60 frames per second or disable it.

- `!ping`

    Shows statistic of connection.

    **Output in-game Example:**

    ![Ping Output](img/!ping.png)

- `@showdelay`

    Shows or hides the red "Cannot use the skills" message.

    **Output Example:**

    `[Storm Gust] Cannot use the skills.`

- `@noask`

    Toggles automatic rejection of deals and invites.

- `@camerainfo`

    Displays/hides camera information from the client.

    `@camerainfo {<range> <rotation> <latitude>}`

    If arguments are given, sets camera position.

    **Output in-game Example:**

    ![Camerainfo Output](img/@camerainfo.png)

## General Commands

- `@commands`

    Displays a list of available commands to the player.

- `@help <command>`

    Displays the help message for the specified command.

- `@instanceinfo`

    Shows your weekly run count for every instance, tracked both per account and per hardware ID.

- `@exp`

    Displays current levels and % progress.

- `@showexp`

    Toggles the display of experience gain messages.

    **Output in-game Example:**

    ![ShowExp Output](img/@showexp-output.png)

- `@exptrack`

    Tracks EXP gained per session. Start, pause and reset via `@exptrack`, quick summary with `@exptrack view`. Progress persists through relogs.

- `@mapexp`
  The @mapexp command introduces a rotating bonus EXP zone that updates every 48 to 72 hours. During this period, selected areas grant an additional 20–30% EXP.

- `@event`

    Join open registrations, see which event is currently running, and check the schedule of all `4` [automated events](auto-events.md). Works from towns and town interiors. Replaces `@bombring` and `@dice`.

- `@memo {<1-4>}`

    Saves a warp point for the "Warp Portal" skill.

- `@hideloot`
    Blocks display of trash loot on the ground. Disabled by default on every login.

- `@rodexlog`

    Displays your Rodex (mail) log, `10` entries per page. `10 second` cooldown between uses.

- `@jailtime`

    Displays remaining jail time.

- `@request <message>`

    Sends a message to all connected GMs.

- `@friendinvite <character name>`

    Sends a friend request. A character who is offline gets it when they log in. You can't invite your own characters, and a request that isn't answered expires after 2 hours (a server restart also clears pending requests).

## @settings - Personal Configuration

Personalize your game settings applied on login. Offering a streamlined UI for saving preferences like **announcements, chat channels, and visibility settings**.

`@settings` syncs with in-game commands, so you **don't need to use the menu** separately.

**Output in-game Example:**
![Settings Output](img/@settings.png)

The options in this menu are currently:

1. **Hide Pets** - Only show your pet, or hide all (command available)
2. **Mute Pets** - Toggle pet chatter on/off
3. **Mute Songs** - Toggle audio from bard/dancer songs on/off
4. **Show Rare Drops** - Set a percentage to be informed of rare drops
5. **Card Drop Illustration** - Toggle the card art pop-up when you loot an announced card
6. **Show Experience** - Toggle showing exp on and off
7. **Show Guildmates HP** - Enable HP bar under fellow guild members
8. **Show Teleport Pevious Position** - Shows your last teleport on the minimap
9. **Direct Message Warning** -
10. **Time Mode** - Toggle the night/day cycle between permanent night or day, or keep the default cycle
11. **Item from Storage Weight Limit** - Determine how much weight you can carry from storage when moving items or using `@itemtake`. It applies to personal and guild storage
12. **Anouncement Config** - Options for visibility of overhead announcements
13. **Channel Config** - Options for visibility of active server chat channels
14. **Storage Config** - Rename your 3 storage tabs (up to 23 characters each) or restore their default names, choose the **Bulk Buy Storage**, turn **Open Previous Storage** on or off, and set a storage for **Usables**, **Equips** and **Misc** items, used by [`@cs`](#storage-commands)
15. **Headgears & Costumes (WoE)** - Toggle costume visibility on/off for WoE only
16. **Character Settings** - Per-character options, such as **Hide Cart** for merchant classes and **Arrow Crafting Amount** (1-300 crafts per use) for characters that have learned Arrow Crafting

### Hide Pets
Finding pets distracting? Access these options through the menu, or via commands.

Pets that are not visible will not vocalize. Visible pets are not muted unless you also choose the mute pets option.

- `@hidepet <1-3>`

    Use `@hidepet 1` to hide pets except your own.

    Use `@hidepet 2` to hide your pet and show other pets.
    Use `@hidepet 3` to hide all pets.

### Mute Pets
The Mute Pets option hides all pet talk and emotes for you only — pets still function normally and other players are unaffected.

### Show Rare Drops
The Show Rare Drops option will announce your rare drops to yourself. It is accessed via menu or commands. The value can use decimals, down to a minimum of 0.01% (for example `showrare 0.05`). The announcement goes to the player who actually loots the item, not the one who killed the monster.

- `showrare <0.01-100>`
  Using the command with 0 or no value will disable it.

### Card Drop Illustration
When you loot a card that shows the server drop announcement, its card art pops up on the bottom right of your screen for 5 seconds. Only the player who gets the card sees it. The option is on by default.

### Announcements
The Announcement Config menu consolidates all broadcast announcement options in one place.

Individually turn on or off **Welcome**, **Drop**, **Battlegrounds (BG)**, **Kill**, **Community News**, **MVP**, **Event**, and **PvP Arena** announcements, with your choices saved to your account. A **Drop** announcement for a card names the player who actually looted it (autoloot, pet loot or picked up) and shows which copy of that card it is and on which kill. Cards received through party loot share show no kill count. Cards your pet loots are credited to you, and kills made by your homunculus, mercenary, elemental or pet count towards your kill count. The PvP Arena option hides the arena's server-wide open, reminder, winner and close messages; these messages are shown by default. A new **Colorblind Mode** recolors server announcements to high-contrast yellow for easier reading.

## @lootconfig — Advanced Autoloot System

The `@lootconfig` command provides a **user-friendly UI** for managing autoloot settings and custom loot lists.

![@lootconfig UI](img/@lootgonfig.png)

### ✨ Key Features

- **Toggle Autoloot** – Enable/disable autoloot and set a drop-rate threshold (decimals work, down to 0.01%)
- **Ignore Items** – Exclude up to **100** unwanted items from autoloot
- **Loot Groups** – Create and manage up to **40 custom loot groups**, with up to **100** items each
- **Autoloot by Item Type** – Set a group to loot whole item types, such as Card or Pet Egg
- **Group Functions** – Preset list system
- **Rename Groups** – Fully customizable group names
- **Quick Setup UI** – Easy and fast configuration via interface
- **Persistent Settings** – All preferences are saved and restored on login

### 📦 Loot Group Management

- Add or remove **individual items** per group
- Clear a group by **deleting and recreating** the list
- Each group operates independently
- Only one group can be enabled at a time, in addition to the Main Autoloot
- Supports **fine-grained loot filtering** for different farming needs

### 📋 How to Use `@lootconfig`

You will need the item ID for the ignore list and loot list. Find this info by using `@itemid <item name>` or `@ii`.

#### Configure Main Autoloot

Main Autoloot determines what percentage for general autoloot and the ignore list.

1. Type `@lootconfig` to open the configuration UI
2. Choose **Main Autoloot**
3. Enable or disable autoloot and set a drop rate
4. Add or remove items from ignore list
5. Close the UI, all changes **apply instantly** and **save automatically**

#### Configure Groups

Autoloot groups select only specific items to be looted. If the main autoloot is enabled, that percentage continues to be active unless autoloot is disabled. Items in the ignore list will be looted if present in both lists.

1. Type `@lootconfig` to open the configuration UI
2. Choose your group or **Add Autoloot Group**
3. Manage the group by renaming or deleting
4. Enable or disable the group
5. Choose **Autoloot by Item Type** to turn item types on or off for the group: Healing, Usable, Etc, Weapon, Armor, Card, Pet Egg, Pet Armor and Ammo. They are looted while the group is enabled
6. Add or remove items from the loot list
7. Close the UI, all changes **apply instantly** and **save automatically**

## Storage Commands

Personal storage has 3 tabs: Storage A, B and C. Storage NPCs open Storage A, or your last used tab if you turn on **Open Previous Storage** in [`@settings`](#settings-personal-configuration) > **Storage Config**.

- `@switchstorage` or `@ss`

    Switches to another of your storage tabs while your storage is open. The menu shows how many item slots each tab uses. With guild storage open, it switches between the guild storage tabs you have access to.

- `@compactstorage` or `@cs`

    Stacks your items across all 3 tabs. Every copy of an item goes to the first storage that already holds it (Storage A before B before C), and if that storage is full, the rest goes to the next one. Items of a category you set in **Storage Config** (Usables, Equips or Misc) go to that storage instead. Each tab is also sorted, and you get a recap of how many items moved and stacks merged. Your storage must be open, and you can use it once every 5 seconds.

    With guild storage open, it stacks the guild's items instead. You need both deposit and withdrawal access, and only tabs where you have both are included.

    !!! warning "Restricted Guild Tabs"
        Copies of an item go to the first guild tab that already holds it, so items from a restricted tab can end up in the other one.

## @quickstash - Fast Storage

`@quickstash` sets up two kinds of groups that move items between your inventory and storage in one command.

- **Item Groups** hold consumables, miscellaneous items and equipment, each with an amount.
    - `@itemtake <number>` takes items from storage up to their amount.
    - `@itemput <number>` stores everything above their amount. An amount of `0` stores them all. For equipment, that is every unequipped copy, including refined and carded ones.
- **Gear Sets** save the equipment you are wearing: headgear, armor, weapon, shield, garment, shoes and accessories.
    - `@geartake <number>` takes the set from storage.
    - `@gearput <number>` unequips the set and stores it.

The number is the group's place in its list, as `@quickstash` shows it. Without a number, a command uses your default group. If you have not set one, it shows your list.

### Rules

- Storage must be open. Items move to and from the storage tab that is open. Switch tabs with [`@ss`](#storage-commands).
- Works in towns, in Battlegrounds and in Eternal Bastion.
- Doesn't work while trading, vending or dead.
- Up to 40 groups per character, Item Groups and Gear Sets together, with up to 40 items per Item Group.
- `@itemtake` stops at the weight limit you set under **Item from Storage Weight Limit** in [`@settings`](#settings-personal-configuration), or below 90% weight if you haven't set one.

### How to Use

1. Type `@quickstash` and choose **Item Groups** or **Gear Sets**.
2. For an Item Group, choose **Add Item Group**, then **Add Item** and enter the item ID and the amount to keep in your inventory. Find an item ID with `@itemid <item name>` or `@ii`.
3. For a Gear Set, put on the equipment and choose **Save Current Equipment as New Set**.
4. Open a group to rename it, delete it or change its items. A Gear Set can also be overwritten with what you are wearing now.
5. Choose **Default** in a group to make it your default. You can have one default Item Group and one default Gear Set.
6. Each Gear Set has two options:
    - **Auto-equip on @geartake** puts the set on when you take it.
    - **Store when another set is taken** stores this set when you take a different one.
7. Changes save automatically.

!!! note "Old Commands"
    `@restock` and `@qstore` still work for now, with a group number (`@restock 1`) or your default group, and will be removed later. Your old restock and quick store groups were merged into `@quickstash`. If you haven't logged in since October 15, 2025, set your groups up again.

## @killcount — Enhanced Kill Tracking System

The `@killcount` command has been **fully rewritten** and now features a modern **UI-based tracking system** with session-based monitoring and improved visual feedback.

![Killcount UI](img/@killcountUI.png)

### ✨ Key Features

- Track specific monster kills in your current session
- Track **multiple monsters simultaneously** (default: 5)
- Visual kill counter displayed above your character upon each kill
- Reset function for tracked kills
- “Tracked kills” indicator when using the command
- Total killcount preserved across all monsters
- Shorthand command available: `@kc`

### 📋 Usage

You will need the mob ID. To find the mob ID, use `@mobinfo <mob name>` or `@mi`.

| Command | Description |
| -- | -- |
| `@killcount` | Opens the UI-based tracking system |
| `@killcount <mob ID>` | Track a specific monster |
| `@kc <mob ID>` | Shorthand version of the command |

## @noks - Kill Steal Protection

The `@noks` command prevents kill stealing (KS). In a party, `@nokscheck` can used to confirm everyone has the right setting enabled.

!!! note
    Tickets cannot be submitted for KS issues. Learn and operate within the @noks system to ensure lock of your monsters.

**Lock starts when:**

- Damage is done outside of aggro range of mob
- Mob locks onto a player target

### ✨ Key Features
- **Idle Release** - If a player is idle for `5 seconds` or longer, aggro lock is released
- **Lock Timer** - `15 seconds`, timer does NOT start until another player attempts to KS your mob
- **Hard Cap** - `30 seconds` (will release regardless of variables)
- **MVP/Mini** - Doesn't apply to any MVP/Mini boss that has NoKS null and void
- **Max Mob Count** - Unlimited

### 📋 System UI Options

| Mode      | Description          |
| --------- | -------------------- |
| **Self**  | Only you can attack your mobs - Disables Party/Guild |
| **Party** | Allows party members to attack your mobs |
| **Guild** | Allows guild members to attack your mobs |

## Trade Commands

Check [Vendor System](vendor-system.md) for more information about shops.

- `@autotrade` or `@at`

    Allows you to continue vending offline.
    The client's **Import** function can reopen your last shop, see
    [Vendor System](vendor-system.md#import-your-last-shop).

- `@autotrade2` or `@at2`

    Keeps your shop open while you go back to character select and play other characters on the same account. Log back into the vendor to close it; Zeny and items from sales carry over to the character. See
    [Vendor System](vendor-system.md#autotrade-2).

- `@vendrecap`

    Recap of your last vending run: shop name, when the shop opened and closed, and your total zeny earned. The **View All** option lists every item together with each individual sale - buyer name, timestamp and amount.

- `@whosell <item id or name>` or `@ws`
  Opens the store browsing UI for shops selling the requested item. Shops can only be opened in towns. For more detailed searches: `@ws <+min_refine> <item id or name> <min-price> - <max-price>`. Example: `@ws +7 knife 1000-2000`

- `@whosell2 <item id or name>` or `@ws2`
  Alternative text based list printed in chat of shops selling the requested item. You must navigate directly to the coordinates listed to open the shop.

- `@whobuy <item id or name>` or `@wb`
  Opens the store UI for buying shops asking for the item. Shops can only be opened in towns. For more detailed searches: `@wb <item id> <min-price> - <max-price>`. Example: `@ws red herb 65-90`

- `@whobuy2 <item id or name>` or `@wb2`
  Alternative list in chat of shops buying the item. You must navigate to the shop coordinates listed to access the shop.

## Database Commands

Get quick, accurate information about mobs and items in-game without having to switch tabs.

- `@mobinfo <mob name or ID>` or `@mi` Displays monster information (rates, stats, drops, MVP data).

    **Example:** `@mobinfo Drops`

    **Output in-game Example:**

    ![Mobinfo Output](img/@mobinfo-outline.png)

- `@iteminfo <item name or ID>` or `@ii` Displays item information (type, price, weight, drops).

    **Example:** `@iteminfo Fang of Hatii`

    **Output in-game Example:**

    ![Iteminfo Output](img/@iteminfo-outline.png)

- `@whodrops <item name or ID>`

    Displays a list of mobs which drop the specified item. Only the highest drop rates are shown.

    **Example:** `@whodrops Hand of God`

    **Output in-game Example:**

    ![Dropinfo Output](img/@dropinfo-outline.png)

- `@whereis <monster name or ID>`

    Displays the maps in which monster normally spawns.

    **Example:** `@whereis Demon Pungus`

    **Output in-game Example:**

    ![Whereis Output](img/@whereis-outline.png)

## Guild Commands

- `/guildinvite <player name>`
  Invite a character to your guild, even if they are offline. When they log in they get the guild invite prompt, and you are told whether they accepted or declined. Characters already in a guild are refused right away.

- `@guild`

    All guild functions in a single command:

    - **Storage Logs** — see who accessed guild storage and when. 150 lines per query, time ranges (last 24h / 7d / 30d / all time), Withdraw / Deposit / Both filters. Each entry shows the storage tab used
    - **Bank Logs** — guild bank activity, moved out of the **Guild Agent** NPC
    - **Request Tokens** — request WoE tokens
    - **Management** (guild leader only) — every permission setting per guild position. **Guild Storages** renames the storage tabs and sets **Deposit** and **Withdraw** access for each one, and **Guild Bank Access** does the same for the bank

    Members with deposit or withdrawal access to the bank see its current balance when the menu opens, and can read the bank logs. The guild leader always has full access.

    `@guildbank` and `@guildlog` have been removed — everything now lives in `@guild`.

- `@breakguild <guild_name>`

    Breaks the guild of the attached character. You must be the guildmaster to use this command.

## Fame Ranking Commands

!!! note
    Review UaRO changes to the fame system in [Class Changes](class-changes.md).

- `@blacksmith`

    Show top 20 blacksmiths.

- `@alchemist`

    Show top 20 alchemists.

- `@taekwon`

    Show top 20 taekwons.

## Homunculus and Pet Commands

- `@hominfo`

    Displays homunculus general information and stats.

    **Output in-game Example:**

    ![Hominfo Output](img/@hominfo-outline.png)

- `@homstats`

    Displays homunculus stats in different formats.

    **Output in-game Example:**

    ![Homstats Output](img/@homstats-outline.png)

- `@homtalk <message>`

    Makes your homunculus say a message. Chat through your homunculus is logged and treated the same as coming from you.

- `@pettalk <message>`

    Makes your pet say a message. Chat through your pet is logged and treated the same as coming from you.

## Player Combat Commands

### PVP Commands

Learn more about the [PvP Arena](pvp-arena.md).

- `@pvparena`
  Check the active arena for players and information.
- `@arenarank`
  Check rankings for PVP Arena.


### Battleground Commands

Learn more about [Battlegrounds](battlegrounds.md).

- `@bg`

    Open the Battleground menu directly, including the Battlegrounds [Rankings](battlegrounds.md#rankings).

- `@bg queue` or `@bg join`

    Join the queue for Battleground.

- `@bg leave`

    Leave the Battleground queue.

- `@bg shop`

    Open the Battleground shop.

- `@bg team`

    Show your team's member list and leader during a match.

### King of Emperium (KoE) Commands

Learn more about [King of Emperium (KoE)](king-of-emperium.md).

- `@koerank`
  Shows the longest Emperium holds of the current KoE match. All-time rankings are at **Sir Albrecht** (see [KoE Rankings](king-of-emperium.md#koe-rankings)).

### Duel Commands

Use `@duel` to fight one person 1v1 in a town.

 !!! note "Duel Mechanics"
    The duel will follow the inviter's selected damage mode. Both players are automatically removed when one leaves.

#### ✨ Features

- Restricted to towns (leaving town ends duel)
- Target cursor selection (no name typing)
- Use `@duel` and target another player to invite
- Invited player must `@duel` and target you to accept
- Automatic debuff removal when leaving duel

#### 📋 Damage Modes

| Command       | Mode         | Description                               |
| ------------- | ------------ | ----------------------------------------- |
| `@duel`       | Normal       | Standard damage calculations              |
| `@duel bg`    | Battleground | BG damage mode                            |
| `@duel gvg`   | GvG          | Guild vs Guild damage mode                |
| `@duel leave` | Exit         | Withdraw from duel (both players removed) |

## Channel Commands

- `@channel`
  Open the UI to modify public channel settings and manage private channels.

- `@channel create <channel name> <channel password>`

    Create a new channel.

- `@channel list`

    Lists public channels.

- `@channel setcolor <channel name> <color name>`

    Changes channel color.

- `@channel leave <channel name>`

    Leaves the channel.

- `@channel bindto <channel name>`

    Binds your global chat to the channel.

- `@channel ban <channel name> <character name>`

    Bans a character from the channel.

- `@channel unban <channel name> <character name>`

    Unbans a character from the channel.

- `@channel unbanall <channel name>`

    Unbans everyone from the channel.

!!! info "Private Channels"
    The `#channel` system is configured within in-game **Settings** with its own configuration panel.

    - **Private channels are invite only.**
    - Private channels persist, but will **auto-delete** after `30 days` of no chat activity, or if the
      channel owner does not login for `30 days`.
    - If the **channel owner leaves**, the private channel is destroyed.
    - Leaving or being kicked applies a `30 minute` delay before you can rejoin.
    - The `#trade`, `#party`, and `#recruit` channels have a `180 second` message delay.

## Lite Graphics Plugin (LGP) Commands

LGP makes it easier to see certain skills, particularly AoE spells and songs. It is especially helpful in large group settings like WoE or instance battles.

- `@lgp`

    Toggle the LGP feature on or off.

- `@square <on/off/1-18>`

    Activates a square overlay around your character, with customizable size options.

- `@circle`

    Initiates a circular overlay around your character.

- `@aoes`

    Visualizes skill effect areas with color-coded zones for Storm Gust, Lord of Vermillion, and Meteor Storm.

- `@shake`

    Enables or disables the screen shake effect.