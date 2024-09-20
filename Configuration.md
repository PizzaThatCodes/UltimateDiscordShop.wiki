# Configuration
Once installed, you'll find the main configuration file in the `plugins/UltimateDiscordShop` folder.

## Configuration Options:
### discord-settings.yml
```
general:
  discordToken: ""
  guildID: ""

coin-settings:
  startingCoins: 100
  coin-per-message: "Math.floor(Math.random() * (10 - 1 + 1) + 1);" # Could use a formula here, using JavaScript syntax.
  blocked-channels:
    - "123456789012345678"



embeds:
  shop-embed:
    colour: 0x00ff00
    title: "Shop"
    description: "Buy items with your coins!"
    thumbnail: "https://cdn.discordapp.com/attachments/123456789012345678/123456789012345678/coin.png"
  buy-embed:
    colour: 0x00ff00
    title: "Purchase"
    description: "Thank you for your purchase! Here are your items:"
    footer: "Finish of Purchase complete"
    thumbnail: "https://cdn.discordapp.com/attachments/123456789012345678/123456789012345678/coin.png"
  not-enough-coins-embed:
    colour: 0xff0000
    emphemeral: true
    title: "Not Enough Coins"
    description: "You do not have enough coins to purchase this item!"
    footer: "Finish of Not Enough Coins"
    thumbnail: "https://cdn.discordapp.com/attachments/123456789012345678/123456789012345678/coin.png"
  balance-embed:
    colour: 0x00ff00
    title: "Balance"
    description: "Here is the current balance of %user%:"
    footer: "Finish of Balance"
    thumbnail: "https://cdn.discordapp.com/attachments/123456789012345678/123456789012345678/coin.png"
```

### database.yml
```
schemas:
  ultimateshop:
    type: mysql
    host: localhost
    port: 3306
    database: ultimateshop
    username: root
    password: password
```

### messages.yml
```
general:
  prefix: "&8[&6&lRewards&8] &r"

staff:
  reload: "%prefix% Configuration reloaded!"
  reload-error: "%prefix% An error occurred while reloading the configuration!"
  invalid-argument: "%prefix% Invalid arguments! Please use /staff <additem|removeitem> <codeID>"
  no-console: "%prefix% You can't execute this command in the console!"
  no-permission: "%prefix% You don't have permission to execute this command!"
  add-item:
    usage: "%prefix% Usage: /additem <codeID>"
    exists: "%prefix% This code already exists!"
    success: "%prefix% You have successfully added the item with the code: %code%!"
    no-item: "%prefix% You must hold an item in your hand!"
  remove-item:
    usage: "%prefix% Usage: /removeitem <codeID>"
    not-exists: "%prefix% This code doesn't exist!"
    success: "%prefix% You have successfully removed the item with the code: %code%!"

redeem:
  usage: "%prefix% Usage: /redeem <code>"
  no-console: "%prefix% You can't redeem this code in the console!"
  invalid-code: "%prefix% Invalid code!"
  already-redeemed: "%prefix% This code has already been redeemed!"
  success: "%prefix% You have successfully redeemed the code and received %item%!"
  no-permission: "%prefix% You don't have permission to redeem codes!"
```

### shop-items.yml
```
items:
  SkeletonRank:
    name: "Skeleton Rank"
    description: "Skeleton Rank"
    price: 1000
    itemCode: "SKELETON_RANK"
  Crate_Key:
    name: "Crate Key"
    description: "Crate Key"
    price: 500
    itemCode: "CRATE_KEY"
```

[Go to Home](https://github.com/PizzaThatCodes/UltimateDiscordShop/wiki/Home)