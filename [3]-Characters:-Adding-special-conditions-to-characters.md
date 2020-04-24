# What's a **special condition**?
Some characters from the game have special hardcoded conditions attached to them, and they are scripted in the executable. Some examples of this are:

* Guy can do a chakra dash in the middle of a ninja dash
* Boss characters don't have ultimate jutsus
* Some characters use a special condition to participate in group battles
* Danzo uses a special condition for his insta-kill/insta-death when awakened

You can add conditions like these to your characters.

# How to add special conditions?
You need to create a file named `specialCondParam.xfbin` in your mod's folder. Inside this file, you need to add all the special conditions that you want your characters to have.

The file follows this structure:
![](https://i.imgur.com/N7FKQuC.png)
1. Each entry has 0x20 bytes
2. The first 0x16 bytes are the condition your character will use (see below for a list of conditions)
3. The next bytes are the characode of the character (Example: 01 for 2nrt, 03 for 2ssk, etc)
4. Repeat this for each entry you want to add

**Note:** Characters can only have 1 special condition. If you have more than one for the same character, the game will only use the first one. This also applies if you're adding conditions to the same character but in different mods. It's highly recommended to edit the conditions in "base_game", and add all your new conditions below "COND_CMN".

# List of conditions
These are all the available conditions you can use:
* COND_1CMN: Normal characters use this one by default
* COND_2SIK
* COND_2HDN
* COND_2KKS
* COND_2CYB
* COND_2SCO
* COND_2DDR
* COND_3HNZ
* COND_3TOB
* COND_3TYO
* COND_3MDR_2
* COND_3KBT
* COND_2KNK
* COND_2JRY
* COND_3GAR
* COND_2GAV
* COND_2ORC
* COND_5KGY
* COND_2FOU
* COND_2DNZ: Used by Danzo's special awakening movement of insta-kill
* COND_3GUY: Allows the character to perform a chakra dash in the middle of a ninja dash
* COND_2KBT
* COND_2MDR
* COND_JKKS
* COND_2KIB
* COND_2KNN
* COND_2SGT
* COND_4MKG
* COND_2NRT
* COND_2NRG
* COND_3NRT
* COND_2NRX
* COND_3SSK
* COND_5TYY
* COND_5MDR
* COND_5KDM
* COND_BMDR
* COND_1KNK
* COND_2YMT
* COND_3MDR
* COND_5SKN
* COND_5JRB
* COND_7BRX: Normal storm gauge and jutsu. No UJ.
* COND_7SKD: Normal storm gauge. No UJ. Using jutsu makes the character do a back chakra dash.
* COND_7YRI: Normal storm gauge. No UJ. Using jutsu makes the character do a back chakra dash.
* COND_7NRN
* COND_7SSX
* COND_7MMS: No storm gauge. No UJ.
* COND_7KIN: No storm gauge. No UJ.
* COND_7GAR
* COND_7MTK
* COND_8MMS
* COND_8KIN
* COND_8KNK
* COND_8SIK
* COND_8TYO
* COND_BKRL
* COND_BSSN
* COND_BOBT
* COND_BKRS
* COND_B3HS
* COND_BGKT
* COND_BAOD
* COND_BKTY
* COND_1JBR
* COND_2JBR
* COND_3JBR
* COND_4JBR
* COND_5JBR
* COND_6JBR
* COND_BJYD
* COND_GFSA: Allows the character to be used in group battles
* COND_BKKX: Allows the character to be used in group battles
* COND_B5OB: Allows the character to be used in group battles
* COND_B4NR: Allows the character to be used in group battles
* COND_B2NR: Allows the character to be used in group battles
* COND_BJB1
* COND_BJB2
* COND_BJB3
* COND_BJB4
* COND_GFSA
* COND_BGRG
* COND_GZTU
* COND_BRSK
* COND_BKMS
* COND_BKSR
* COND_BOBK
* COND_BNRX
* COND_BSSX
* COND_BISS: No storm gauge. No UJ.
* COND_BMNK: No storm gauge. No UJ.
* COND_7MMV: No storm gauge. No UJ.