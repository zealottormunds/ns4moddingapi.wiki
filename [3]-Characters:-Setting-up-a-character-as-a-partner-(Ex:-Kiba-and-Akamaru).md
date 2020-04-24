# Setting up a character as a partner
You can assign partners to any character in the game.

The following characters are the base partners on the game:
* 2par
* 2kkg
* 2akm
* 2krs
* 1akm
* 1krs
* 2scx
* 8aem

If the character you want to use as a partner is any of those, you can simply add them as a companion in your DuelPlayerParam file. However, if the character you want to use is none of those, then you have to add partner settings to it before using it. This can be done with a simple file in your mod's folder, named `partnerSlotParam.xfbin`, which we will learn in the following tutorial.

# How to create a partnerSlotParam file
The steps to create this file are pretty simple.
1. Go to your mod's folder, and create a new file named `partnerSlotParam.xfbin`.
2. Open this file in an hex editor.
3. First, write the type of partner you want to add. You can use the following types:
* PARTNER_TYPE_2PAR _(Useful for puppets)_
* PARTNER_TYPE_2KKG _(Useful for puppets)_
* PARTNER_TYPE_2AKM _(Useful for normal companions)_
* PARTNER_TYPE_2KRS _(Useful for puppets)_
* PARTNER_TYPE_1AKM _(Useful for normal companions)_
* PARTNER_TYPE_1KRS _(Useful for puppets)_
* PARTNER_TYPE_2SCX _(Useful for puppets)_
* PARTNER_TYPE_8AEM _(Useful for normal companions)_
4. After the partner type, write 6 empty bytes (00 in HEX)
5. Write the characode number of your character (Example: 2nrt is 01, 2nrx is 02, etcetera)
6. Write 00 until your entry is 0x20 bytes long.
7. Repeat from step 3 onwards for each partner that you want to add.

Sample file:
![](https://i.imgur.com/JO8STIh.png)

# How to set my character as someone's partner?
After you have done the previous steps, you only have to set your character as someone else's companion. This can be done in duelPlayerParam, either manually or with the character manager. If you're doing it in the manager, you have to edit the "Partner" text box. In it, write the characode id of the partner you just added (Example: 2nrt).

If you're doing it manually, you have to go to a character's entry and measure 0x148 bytes from the beginning of the section. In those bytes, write the characode id of the partner you added.

![](https://i.imgur.com/5H0x3j6.png)
![](https://i.imgur.com/aEDPiEU.png)