# Functions
The card collection app has a few functions that the user can use, but the app has also a lot of potential allowing us to add more functions in the future.
Currently the app has 6 functions excluding 0.Exit function.

Each functions core functionality is stored in **CardAPI.kt** which is **imported** to **Main.kt** and called in the menu functions. We are going to briefly explain each function and how it works and what we could improve and implement to these functions.

All of the functions in this app come with validation which makes sure that the app will not crash on the user. The app crashing would cause the user to lose progress they have made.

List of functions:
* [adding cards](#1)
* [updating cards](#2)
* [deleting cards](#3)
* [listing cards](#4)
* [search by name](#5)
* [number of cards](#6)
* [number of cards by rarity](*7)

***

<h3 name="1">addCard()</h3>
This function |1) Add Card| allows the user to add a card to their collection.

```Kotlin
    fun add(card: Card): Boolean{
        return cards.add(card)
    }
```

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

The following code block is the addCard() function. You can see that the validation of the rarities and quality are done in their own Utility files. This allows us to get rid of repeated code and make the code cleaner and more readable.

```Kotlin
    // validate if the rarity is one of the allowed categories
    while(!RarityUtility.isValidRarity(rarity)) {
        // if the category is correct then break out of the while loop
        if(RarityUtility.isValidRarity(rarity)){
            break
        }
        rarity = readNextLine("Enter card rarity \n (common, uncommon,rare,very rare, ultra rare): ")
    }
    // getting the user to enter card quality between 1-10
    var quality = readNextInt("Enter card quality(0 to 10): ")
    while(!Utilities.validRange(quality,0,10)) {
        // if the quality is in-correct then ask user for input again
        quality = readNextInt("Enter card quality(0 to 10): ")
        // if the quality is within range
        if(Utilities.validRange(quality,0,10)){
            break
        }
    }
```

***

<h3 name="2">updateCard()</h3>
This function allows the user to update an already existing card.

Once the user has chosen this option, they will be prompted to enter the new details.

These details are:
- card name
- card number
- card rarity
- card quality

We cannot add any validation for card name as cards have different names. We also cannot add validation to card number as typically a card belongs to a set an the amount of cards in a set is variable, meaning it can be any number of cards.

But we can add validation to rarity and quality. Typically cards have different types rarities that usually determine the cards value. The rarities are typically:
- common
- uncommon
- rare
- very rare
- ultra rare

Next we validate quality. Quality is usually a number from 1 to 10, 1 being lowest and 10 being the highest. The quality of the card is a major factor in determining the cards value. Quality is assigned depending if the card is damaged or how centered it is.

The update function takes in the new details and assigns them to the hosen card. There is validation in the update function to check if the cards array is empty. If the card array is not empty then we proceed to update the card. We also display a message in the console if the card was created or not.

The validation of the rarity and quality is the same as the addCard functions. We used the utilities to validate the entered details.

```Kotlin
    fun updateCard(indexToUpdate: Int, card: Card?): Boolean {
        //find the card object by the index number
        val foundCard = findCard(indexToUpdate)

        //if the note exists, use the card details passed as parameters to update the found card in the ArrayList.
        if ((foundCard != null) && (card != null)) {
            foundCard.name = card.name
            foundCard.cardNum = card.cardNum
            foundCard.rarity = card.rarity
            foundCard.quality = card.quality
            return true
        }

        //if the card was not found, return false, indicating that the update was not successful
        return false
    }
```

***

<h3 name="3">deleteCard()</h3>
The user is also able to delete existing cards. When the user choses option 3 to delete a card, a list of all the cards will be displayed and the user is prompted to enter the index of the card to delete.

When the user enters the index, we validate if the card to delete exists to display a message to the user if the deletion was successful or not. 

This is possible as we create a variable that then we can cuse to validate if the card exists. This variable is also responsible for deleting the card as we call the deleteCard function from CardAPI and pass in the index of the card to delete.

```Kotlin
// list the cards
    listAllCards()
    // if there are cards
    if (cardAPI.numberOfCards() > 0) {
        //only ask the user to choose the card to delete if card exist
        val indexToDelete = readNextInt("Enter the index of the card to delete: ")
        //pass the index of the card to CardAPI for deleting and check for success.
        val cardToDelete = cardAPI.deleteCard(indexToDelete)
        if (cardToDelete != null) {
            println("Delete Successful! Deleted card: ${cardToDelete.name}")
        } else {
            println("Delete NOT Successful")
        }
    }
```

More validation is done in CardAPI deleteCard function to ensure that the passed in index is correct and within the size of the card arraylist. 

This is done with the use of the utilities function that we have created. This function takes in the index and an arraylist, which is the cards arraylist. Then the function checks if the index is within the size and returns the result. If the index is within the size then we return as true, else as false.

```Kotlin
fun isValidListIndex(index: Int, list: List<Any>): Boolean {
        return (index >= 0 && index < list.size)
    }
```

***

<h3 name="4">listCards()</h3>

The lsitCards function can be called by the user with the option 4. This function displays a sub-menu with three more options for the user to choose from. The chosen option will then display cards specific to the functions. For example if the user enters option 2, they will be prompted to enter the quality of the cards they want to view. This will display cards only of said quality.

```Kotlin 
fun listCards() {
    // if there are notes
    if (cardAPI.numberOfCards() > 0) {
        val option = readNextInt(
            """
                  > --------------------------------
                  > |   1) View ALL cards          |
                  > |   2) View by quality         |
                  > |   3) View by rarity          |
                  > --------------------------------
         > ==>> """.trimMargin(">"))

        when (option) {
            1 -> listAllCards();
            2 -> listByQuality();
            3 -> listByRarity();
            else -> println("Invalid option entered: " + option)
        }
    } else {
        println("Option Invalid - No cards stored");
    }
}
```

This function contains validation to make sure that the app does not crash.

The third option from the sub-menu works the same as option 2 but instead of listing cards by quality we list cards by rarity. This option also calss a function that displays another menu form which the user can chose the rarity of the cards to list.

```Kotlin
// list by rarity function
// this function prints a sub-menu which the user can choose from
fun listByRarity() {
    // if there are cards
    if (cardAPI.numberOfCards() > 0) {
        val option = readNextInt(
            """
                  > --------------------------------
                  > |   1) common                  |
                  > |   2) uncommon                |
                  > |   3) rare                    |
                  > |   4) very rare               |
                  > |   5) ultra rare              |
                  > --------------------------------
         > ==>> """.trimMargin(">"))

        when (option) {
            1 -> println(cardAPI.listByRarity("common"))
            2 -> println(cardAPI.listByRarity("uncommon"))
            3 -> println(cardAPI.listByRarity("rare"))
            4 -> println(cardAPI.listByRarity("very rare"))
            5 -> println(cardAPI.listByRarity("ultra rare"))
            else -> println("Invalid option entered: " + option)
        }
    } else {
        println("Option Invalid - No cards stored");
    }
}
```

Lastly the first option displays all details of the cards along with their index. This is used when updating cards or deleting cards.

```Kotlin
// this function will allow the user to display all the existing cards
fun listAllCards(){
    //logger.info{"listCards() function invoked"}
    if(cardAPI.numberOfCards() > 0){
        println(cardAPI.listAllCards())
    }else println("No cards stored")
}
```
***

<h3 name="5">searchByName()</h3>

The search by name function can be used by the user to find all cards that contain said name or word. This function would be very useful if the collection of cards had a large number of cards stored. Searching for a card by name would be much more efficient than having to look at each card individually from a list.

When the user choses option 5, they are prompted to enter the name of the card that they want to search for. This option then passes the entered name to another function that is stored in CardAPI. This is a lambda function that filters through the cards arraylist. If a card contains the passed in name, the function creates a string that separates each of the cards with `\n`. This allows us to display the cards details in a clean and readable manner.

```Kotlin
    // this function looks through the cards and displays cards with
    // the corresponding name.
    fun searchByName(name: String) =
        cards.filter { card -> card.name.contains(name, ignoreCase = true) }
            .joinToString(separator = "\n") { card -> cards.indexOf(card).toString() + ": " + card.toString() }
```
***

<h3 name="6">numberOfCards()</h3>

This function is very simple. We display the size of the cards arraylist size. This tells us how many cards are currently in the array.

```Kotlin
    // returns the amount of cards.
    fun numberOfCards(): Int {
        return cards.size
    }
```

This function is only used to display the amount of cards that are in the cards arraylist.

***

<h3 name="7">numberOfCardsByRarity()</h3>

This function displays the amount of cards by rarity that are stored in the cards arraylist. This function is used to quickly and efficiently display the amount of cards for each rarity. This cuts down on the time that the user would have to spend on counting their cards if they wanted to know how many common or rare cards they own.

```Kotlin
    // this function is responsible for counting cards from all rarities.
    fun numberOfCardsByRarity(): String {
        var numOfCardsByRarity =
            """
                 >---------------------------------------
                 >|      NUMBER OF CARDS BY RARITY      |
                 >---------------------------------------
                 > Common: ${numberOfCommons()}        
                 > Uncommon: ${numberOfUncommons()}    
                 > Rare: ${numberOfRares()}            
                 > Very Rare: ${numberOfVeryRares()}   
                 > Ultra Rare: ${numberOfUltraRares()} 
                 >
            """.trimMargin(">")
        return numOfCardsByRarity
    }

    // functions responsible for counting cards by rarities
    fun numberOfCommons(): Int = cards.count { card: Card -> card.rarity.equals("common") }
    fun numberOfUncommons(): Int = cards.count { card: Card -> card.rarity.equals("uncommon") }
    fun numberOfRares(): Int = cards.count { card: Card -> card.rarity.equals("rare") }
    fun numberOfVeryRares(): Int = cards.count { card: Card -> card.rarity.equals("very rare") }
    fun numberOfUltraRares(): Int = cards.count { card: Card -> card.rarity.equals("ultra rare") }
```

This function displays a more decorated list which shows the amount of cards for each rarity. We created 5 lambda function that return an int. These functions count the amount of cards for each rarity and then are called in the numberOfCardsByRarity function which then returns a string variable with all of the information to display.

***
