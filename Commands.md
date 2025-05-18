## Note
Only admins can use this commands

## Add Command
Command: `/stackable add <Item> <Count>`

Example: `/stackable add minecraft:apple 4`

Result: This will add a item to the config list, now the item stack max size of apple has been change to 4. If you write twice the same item, this will make the mod tell you to use the edit command **(The minimun stack is 1 and the maximum is 1 Billion)**

![2025-04-18_03 04 48](https://github.com/user-attachments/assets/bdb0924b-0ea9-4c3f-aef8-bd7a9daab820)

## Edit Command - List
Command: `/stackable edit list <Item> <Count>`

Example: `/stackable edit list minecraft:apple 24`

Result: This edits the maximum stack size of an item added from the config item list, using the same command we use before, we change the stack max size from the apple. Only item from the config file added in item list will work for edit command.

![2025-04-18_03 13 26](https://github.com/user-attachments/assets/473da3bb-7b1c-4e00-beb6-c06ce03085ad)

## Edit Command - Group
Command: `/stackable edit group <Type> <Count>`

Example: `/stackable edit group banner 24`

Group Values: `banner` `bannerPattern` `bed` `boat` `bucket` `horseArmor` `minecart` `musicDisc` `potion` `shulkerBox` `sign`

Result: This edits the maximum stack size of the group, If you add any item included in a group this will work and you can change the item each one by one, for example you want the red bed item max stack size change it to 4, the other beds will set it to 64.

![2025-04-18_03 21 31](https://github.com/user-attachments/assets/ebe4e146-6b4a-48e6-93f1-19158fc14772)

## Edit Command - MaxDefault
Command: `/stackable edit maxDefault <Count>`

Example: `/stackable edit maxDefault 1000000000`

Result: This will allow you to change the default maximum stack of items, the maximum that can be placed is 1 billion. Note: this will only affect the items with 64 of stack size, also this will not affect the items changed by groups and the config list

![2025-05-18_02 39 09](https://github.com/user-attachments/assets/a52c2dca-5744-442b-80a3-611397d5cc82)

## Client Command - CountType
Command: `/stackable client countType <Type>`

Example: `/stackable client countType name`

Type Values: `tooltip` `name` `none`

Result: This will change the format of how the number of stacks is displayed if the item has more than a thousand in quantity. By default the config value is `tooltip` like the second image.

![2025-05-18_02 46 25](https://github.com/user-attachments/assets/5e17fad1-39cd-4b8e-af80-dcc25b23ab6b)
![2025-05-18_02 46 58](https://github.com/user-attachments/assets/9253e3ef-6333-48c1-bee3-22481030b768)

## Client Command - ShowHeldItem
Command: `/stackable client showHeldItem <Boolean>`

Example: `/stackable client showHeldItem true`

Result: This will cause that every time you change the item to the one that has more than a thousand in quantity, it will cause the quantity of the item to be displayed. By default is true.

![2025-05-18_02 53 36](https://github.com/user-attachments/assets/e55d20b7-b0b1-4d35-b1b8-cc161458b9e0)

## Remove Command
Command: `/stackable remove <Item>`

Example: `/stackable remove minecraft:apple`

Result: This will remove an item from the config file, in this case the max stack size of the apple will be return to his normal stack size

![image](https://github.com/user-attachments/assets/a2597d9f-1892-47de-a6af-c8a786e753f7)

## Help Command
Command: `/stackable help`

Result: This will take you to the StackableItems wiki page.

![2025-05-18_02 33 18](https://github.com/user-attachments/assets/0a4e0f84-dbed-4c08-baa8-eeaa2ae04b63)
