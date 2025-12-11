Our slot machine game is split up into multiple Verilog files, with one top module that the rest of the modules are called into. While our top module actually implements most of the physical appearance of our game, our other modules help implement most of the behind-the-scenes logic, such as a random number generator, a ROM file for images, and an ASCII character bank. Using these it allowed us to troubleshoot when needed quickly and efficiently. Below we will describe each module and what its use was for our project.

[vga_driver_memory.v](https://github.com/blackfcm/ECE287---Slot-Machine-Game---Blackford-Bodie/blob/main/vga_driver_memory.v) 

[sprite_rom.v](https://github.com/blackfcm/ECE287---Slot-Machine-Game---Blackford-Bodie/blob/main/sprites_rom.v)

[character_rom.v](https://github.com/blackfcm/ECE287---Slot-Machine-Game---Blackford-Bodie/blob/main/character_rom.v)

[lfsr.v](https://github.com/blackfcm/ECE287---Slot-Machine-Game---Blackford-Bodie/blob/main/lfsr.v)

