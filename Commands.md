## Note
Only admins can use this commands

## Add Command
Command: `/stackable add <Item> <Count>`

Example: `/stackable add minecraft:apple 4`

Result: This will add a item to the config list, now the item stack max size of apple has been change to 4. If you write twice the same item, this will make the mod tell you to use the edit command

![2025-04-18_03 04 48](https://github.com/user-attachments/assets/bdb0924b-0ea9-4c3f-aef8-bd7a9daab820)

## Edit Command - list
Command: `/stackable edit list <Item> <Count>`

Example: `/stackable edit list minecraft:apple 24`

Result: This edits the maximum stack size of an item added from the config item list, using the same command we use before, we change the stack max size from the apple. Only item from the config file added in item list will work for edit command.

![2025-04-18_03 13 26](https://github.com/user-attachments/assets/473da3bb-7b1c-4e00-beb6-c06ce03085ad)

## Edit Command - Group
Command: `/stackable edit group <Type> <Count>`

Example: `/stackable edit group banner 24`

Result: This edits the maximum stack size of the group, there is 9 types of groups, `banner`, `bannerPattern`, `boat`, `bucket`, `horseArmor`, `minecart`, `musicDisc`, `potion`, `sign`. If you add any item included in a group this will work and you can change the item each one by one, for example you want the red bed item max stack size change it to 4, the other beds will set it to 64.

![2025-04-18_03 21 31](https://github.com/user-attachments/assets/ebe4e146-6b4a-48e6-93f1-19158fc14772)

## Remove Command
Command: `/stackable remove <Item>`

Example: `/stackable remove minecraft:apple`

Result: This will remove an item from the config file, in this case the max stack size of the apple will be return to his normal stack size

![2025-04-18_03 28 46](https://github.com/user-attachments/assets/4d4e62a9-cc89-403f-b146-41060eb958b2)
