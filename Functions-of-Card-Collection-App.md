# Functions
The card collection app has a few functions that the user can use, but the app has also a lot of potential allowing us to add more functions in the future.
Currently the app has 6 functions excluding 0.Exit function.

Each functions core functionality is stored in **CardAPI.kt** which is **imported** to **Main.kt** and called in the menu functions. We are going to briefly explain each function and how it works and what we could improve and implement to these functions.

All of the functions in this app come with validation which makes sure that the app will not crash on the user. The app crashing would cause the user to lose progress they have made.

List of functions:
* [adding cards](#1)
* [updating cards](#2)
* [deleting cards](#3)
* [listing all cards](#4)
* [searching for cards by rarity](#5)
* [searching for cards by name](#6)

***

<h3 name="1">addCard()</h3>
This function |   1) Add Card                       | allows the user to add a card to their collection.

When the user choses option 1 from the menu, they will be asked to enter details of the card that they want to add. 

Those details are:
* name
* card number
* rarity
* quality

These details are being validated as the user is entering them.

First validation process occurs when the user enters the rarity of the card. There are pre-set rarities that the user can enter. 

These rarities are:
* common
* uncommon
* rare
* very rare
* ultra rare

If the user enters a rarity that does not match one of the preset rarities then the user is prompted to enter the rarity once again. To make it easier for the user to know which rarities are available, we have displayed a list of rarities when asking the user to enter a rarity. This should make it easier for the user to enter a correct rarity.

***

<h3 name="2">updateCard()</h3>


***

<h3 name="3">deleteCard()</h3>


***

<h3 name="4">listAllCards()</h3>


***

<h3 name="5">searchByRarity()</h3>


***

<h3 name="6">searchByName()</h3>


***
