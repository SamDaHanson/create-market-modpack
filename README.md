<img src="icon.png" width="128" alt="Create-Market Modpack icon">

# Create-Market Modpack

A Minecraft modpack where every player runs a company. It is built on Create. Follow the quests to new machines, or mass-produce goods for 233 Factory Goals, from planks to cars and rocket engines.

**This is alpha 0.20.1, an early test version.** It had a short check only, and nobody has really played it yet. Expect rough edges.

- [Download the pack file](https://github.com/SamDaHanson/create-market-modpack/raw/main/Create-Market-Modpack-0.20.1-alpha.mrpack) (23 MB)
- [How to set it up, step by step](https://claude.ai/artifact/Tdj6Gws1TXvSmdBvX1hmmG#play)

## This test version keeps a play log

It helps us balance the pack. It writes down coins, quests, goods, choices, screens, deaths, time, frame rate and lag, for everybody in that world.

- **It is sent nowhere.** It stays in the world’s own folder (`playlog`). On a server, that is the server’s folder.
- **`/playlog off` switches it off**, in singleplayer or as an operator on a server.
- `/coins` shows what you earned. F6 or `/mark` marks a moment as fun, boring or confusing.

## New in alpha 0.20

- **One balance:** coins are a number now, shown above your inventory. Sales, quests, villagers and shops all use it. Pay a friend on the Accounts page of your Company Desk, even while they are offline.
- **Deliveries start at your Warehouse.** You can only pack there, and distances count from it. Customers are 1,500 to 20,000 blocks away, depending on its stars. Far trips pay much more: goods worth 100 coins pay about 147 over 1,500 blocks, 205 over 5,000 and 730 over 20,000.
- **Two kinds of orders:** some customers order again and again, and notes marked One-time come once. New offers come every season, and an order you accepted has no time limit.
- **Docks and platforms** take deliveries at sea and in the sky.
- **Fewer buildings in the world**, farther apart. Castles and other hostile places no longer order.
- **Ore by land:** every land has its own ores, at 75%, 40% or 20% of regular Minecraft. Infinite blocks are farther apart.
- **Crops grow only in their own lands**, and every seed says where. Greenhouses need the perk Greenhouse license.
- **Pin** a quest or a Factory Goal, and its progress stays on the right of your screen.
- New perk: Far customers. There are 175 now. Side orders are gone, and their goods sell as before.

## New in alpha 0.19.0

- **Market:** while it is closed for you, it shows only your first goal and a green button to hand in 90 planks. Goods, Factory Goals and Companies are tabs in one window. A good appears once its quest is done, or once you have made or held it.
- **Goal Book:** every level has its own row, and later levels are gray.
- **Quest book:** 1,682 quests. After Welcome only two are open. Gold is an open main quest, white an open side quest, purple means done but not turned in, and green means finished.
- **Deliveries:** twelve kinds of places order from you, and each wants what suits it. Walled villages order arms and armor, and all can ask for tools.
- **Protected buildings:** nobody can take apart the villages, houses, castles and other places that order, so that you can deliver to different locations. You can remove blocks that you placed there yourself.
- **Crops:** every crop has its own lands and seasons, and each seed says where it grows best. A greenhouse helps in winter.
- **Jewelry:** gold rings, pearl necklaces and diamond rings from production lines, and finer pieces in the Workshop.
- **New perks:** Master jeweler, Favorite customer and Sweet dreams. There are 174 now.
- **Land:** villages, rubble, loot balloons and small pieces are half as common.

## Fixed in alpha 0.18.1

**If you have 0.18.0, please update, and update your server too.** Your world carries over.

- Farming could crash the game: planting a crop or opening the Farmer's Almanac could close the world.
- The light was dark and flickered right after loading a world.

## New in alpha 0.18.0

- **A new Goal Book:** a board of tiles. Click one to see your progress, what to do now and the perk it gives.
- **A clearer market:** sort by price or A to Z, and a gear marks the goods that a Factory Goal needs. The first opening no longer makes you wait.
- **Fewer frame drops:** far land now loads with less work for your processor. For a frame rate counter, open Options, Video Settings, type "show fps", tick Show FPS and press Apply.
- **No extra ore at the start.** Grass drops only seeds of crops that grow in that land. Wheat seeds come from grassland, forest, blossom and savanna.
- The world type is now called "Samified Lands".
- Quests you can do now have a white outline, and the picture book has clearer first pages.

## New in alpha 0.17.0

- **Company Book:** free from your Company Desk from company level 2. It shows your whole company, wherever you are.
- **Market Tablet:** live prices, price graphs and recent trades in your hand. It comes with the perk that was called Long view.
- **Smelting with a fan now needs fuel.** Put a Blaze Burner in front of the fan and keep it fed. Lava no longer smelts.
- **Storm brew is a perk now.** Once you unlock it, your rum casks can become Storm Rum. Ships you build yourself count too.
- The Bar’s fifth star needs 4 Neon Tubes.
- Price graphs always show the normal price.

## New in alpha 0.15.0

- Trucks can deliver your crates by themselves. You draw the road, build a station at each end and put a villager in the driver’s seat. Six quests and a chapter in the picture book show how.
- Fixed: a world could stop when a new automated airship flew off before the first save. **If you play 0.14.0, please update.**

Hills, crossings, several trucks on one road and several players are not tested yet.

## Before you play

- **Worlds from alpha 0.19.0 and 0.20.0 keep going**, with your coins, company, quests and buildings. Import the new file as a new pack in the app, then copy your world’s folder from `saves` of the old one to `saves` of the new one. Keep a copy somewhere safe, and don’t open it in the old version afterwards.
- **What changes in that world:**
  - Coins you carry go into your balance at once. Coins in chests go in when you take them out.
  - **Crops in the wrong land stop growing at once**, and greenhouses stop unless your company has the perk Greenhouse license. Look at your farms first.
  - You need a Warehouse to pack and deliver. You can build one at company level 2. Deliveries you accepted stay and pay as agreed.
  - Hostile places stop ordering, unless a company already delivered there.
  - New buildings and ore amounts come only in land nobody has visited. Infinite blocks you know stay.
- **Older worlds:** those from 0.14.0 to 0.18.1 should keep going too, but we haven’t tried them with this version. Make a copy first. If you come from 0.16.0 or older and smelt with a fan and lava, swap the lava for a fed Blaze Burner. Worlds from 0.12.1 and older are best left in their old pack.
- **Known problem:** at the Company Desk, the button Move up covers part of the line about its cost.
- **Not tried in the game yet:** sky platforms, bigger orders and several players.
- **If you run a server, update it too.** The server and every player need this version.
- **Give the game 8 GB of memory** (8192 MB in the Modrinth App). You need a computer with 16 GB, and Minecraft: Java Edition.
- **Press F8 to turn the shaders off** if the game runs slowly.
- The app downloads the other mods, about 897 MB, when you import the file.

The shaders are [Complementary Unbound](https://modrinth.com/shader/complementary-unbound) by EminGT.

## Older versions

[Alpha 0.19.0](https://github.com/SamDaHanson/create-market-modpack/raw/main/Create-Market-Modpack-0.19.0-alpha.mrpack) (23 MB)

[Alpha 0.18.1](https://github.com/SamDaHanson/create-market-modpack/raw/main/Create-Market-Modpack-0.18.1-alpha.mrpack) (22 MB)

[Alpha 0.17.0](https://github.com/SamDaHanson/create-market-modpack/raw/main/Create-Market-Modpack-0.17.0-alpha.mrpack) (22 MB)

[Alpha 0.16.0](https://github.com/SamDaHanson/create-market-modpack/raw/main/Create-Market-Modpack-0.16.0-alpha.mrpack) (22 MB)

[Alpha 0.15.0](https://github.com/SamDaHanson/create-market-modpack/raw/main/Create-Market-Modpack-0.15.0-alpha.mrpack) (22 MB)

[Alpha 0.14.0](https://github.com/SamDaHanson/create-market-modpack/raw/main/Create-Market-Modpack-0.14.0-alpha.mrpack) (20 MB), without the airship fix

[Alpha 0.12.1](https://github.com/SamDaHanson/create-market-modpack/raw/main/Create-Market-Modpack-0.12.1-alpha.mrpack) (19 MB)

[Alpha 0.10.2](https://github.com/SamDaHanson/create-market-modpack/raw/main/Create-Market-Modpack-0.10.2-alpha.mrpack) (21 MB)
