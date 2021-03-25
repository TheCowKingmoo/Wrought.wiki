

- Coke Oven
  - (crafing name, input 1, output 1, output 2, fluid output, time in seconds)
  - <recipetype:wrought:honey_comb_coke_oven>.addRecipe("coke_water", <item:minecraft:dirt>, <item:minecraft:sand>, <item:minecraft:sand>, <fluid:minecraft:water> * 222, 5);


- Bloomery
  - (crafing name, input 1, input 2, output 1, output 2, time in seconds, temperature smelting can start at)
  - <recipetype:wrought:bloomery>.addRecipe("test_glass", <item:minecraft:sand>, <item:minecraft:sand>, <item:minecraft:glass>, <item:minecraft:glass>, 5, 1000);

- Blast Furnace
  - (crafing name, input 1, input 2, input 3, output 1, output 2, output 3, fluid output 1, fluid output 2, time in seconds, temperature smelting can start at)
  - <recipetype:wrought:blast_furnace>.addRecipe("test_stone", <item:minecraft:dirt>, <item:minecraft:gravel>, <item:minecraft:sand>, <item:minecraft:stone>, <item:minecraft:glass>, <item:wrought:slag_item>, <fluid:minecraft:water> * 222, <fluid:minecraft:lava> * 222, 5, 1000);
