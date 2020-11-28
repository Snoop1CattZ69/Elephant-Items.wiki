```YAML
SomeItem:
  material: WOOD_SWORD
  #works as durability if unbreakable = true and server version between 1.9-1.13.2,
  #otherwise works as CustomModelData
  data: '5'
  level: '5'
  rarity: 'Epic'
  display:
    display-name: '&6SomeName'
    lore:
    - '&4Lore is Footer'
    description:
    - '&7Description is Header'
  repairable: 'false'
  is-unbreakable: 'true'
  max-durability: '200'
  item-flags:
  - HIDE_ATTRIBUTES
  - HIDE_DESTROYS
  - HIDE_DYE
  - HIDE_ENCHANTS
  - HIDE_PLACED_ON
  - HIDE_POTION_EFFECTS
  - HIDE_UNBREAKABLE
  enchantments:
  - DAMAGE_ALL:2
  stats:
    ranged_damage: '15.0-20.0'
    critical_chance: '+7'
    max_health: '-5%'
    dodge: '5'
#TWO_HANDED, SHIELD, ARMOR_HELMET, ARMOR_CHESTPLATE, ARMOR_LEGGINGS, ARMOR_BOOTS, TOOL
  type: ONE_HANDED 
```
![Example](https://i.imgur.com/xd1Qqot.png)