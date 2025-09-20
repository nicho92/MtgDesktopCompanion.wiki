The card generator module will use [editor plugins](Plugins#editor) to rendering your cards.


# ToolBar

![image](https://github.com/user-attachments/assets/24dfcf2a-9f79-4f6e-b330-9b1de130ee17) : Choose the set to save the card.

![image](https://github.com/user-attachments/assets/0f9e37c4-a604-4b26-a18f-b56df5c3b8b5) : create a new card

![image](https://github.com/user-attachments/assets/59fac66e-29e1-464d-b18e-d07d9b151394) : Generate a card from an IA prompt. See [IA](Plugins#ia)

![image](https://github.com/user-attachments/assets/b569315f-1401-4031-9b21-b669a7a671ab) : save the card

![image](https://github.com/user-attachments/assets/0eca3a6a-1ae4-4029-9816-fffdbd59cbf4) : import from an existing card

![image](https://github.com/user-attachments/assets/c7419ea3-225e-427d-b254-b19c10bc34bb) : rendering the card

![image](https://github.com/user-attachments/assets/06503563-4d4e-4ea6-b129-f9776c4d6e53) : remove the current card

# Edit your card

You can use the main form to edit card's data. 

## Mana Cost

To set mana cost, just click on the Mana text Field to open the dialog:  
<img width="336" height="193" alt="image" src="https://github.com/user-attachments/assets/1ec73abd-889b-4248-9155-69b6f9d5e1cd" />

Click on mana symbols to compose your cost. Then press <img width="25" height="26" alt="image" src="https://github.com/user-attachments/assets/0289c62a-f447-49da-b49e-cbfb2a962189" /> to import it


## Types and sub types

You can use 3 combobox to set the full type of the card: 

You can choose multiple of each.

* First is used to set super type ( like Legendary, Snow Covered, ...). 
* Second is for the card type ( Creature, Sorcery, .... ) 
* The third one are a free handed sub types : Just use the text box and press enter to set your differents subtypes : 
![image](https://github.com/user-attachments/assets/f46be4c4-85fd-4f4e-9515-1309f9582085)

## Oracle Text

The oracle editor embbed en small helper to get right syntax on your card redaction. It use the selected [generator plugin](Plugins#generator).
You can click on the term you want , then the helper will suggest you logical content from your text .

![image](https://github.com/user-attachments/assets/98391ae0-5b14-45ac-be1c-25a8aeab309c)

click on ![image](https://github.com/user-attachments/assets/ace5d750-b791-4d76-91a5-0dcda44ca5f4) to generate a completly random oracle text


You have also a mana symbols helper to integrate them in your text : 
![image](https://github.com/user-attachments/assets/4091a10e-69d9-4e4d-8b5c-a3fab321d765)


## Choose Picture

Depending on the [chosen plugin](Plugins#editor), you will be able to use URL or Image button.

* URL : Selected plugin can renderer card with an URL of a card on the web.
* Image :  Selected plugin can renderer card with local image card.


# Using IA to generate 

You can use IA by clicking on ![image](https://github.com/user-attachments/assets/59fac66e-29e1-464d-b18e-d07d9b151394).

You'll open a input box to type your prompt : ![image](https://github.com/user-attachments/assets/d10d6987-0184-495a-9dac-ee7f5d7756ef)

Choose a picture and render it ;)

![image](https://github.com/user-attachments/assets/271f947c-38ff-420f-87ab-10c40bcc73a2)







# Rendering

Some renderer can use some metadata to customize your card : like Foil, Text size or promo type.

When finished, just click on ![image](https://github.com/user-attachments/assets/c7419ea3-225e-427d-b254-b19c10bc34bb) to rendering your card

![image](https://github.com/user-attachments/assets/8e8b001d-670b-4a33-8000-0023cf84df01)

you can also see the json format rendering by clicking on ![image](https://github.com/user-attachments/assets/84f74c80-04a0-4ba0-b00a-f8139ff21b52). 

When finish click on ![image](https://github.com/user-attachments/assets/b569315f-1401-4031-9b21-b669a7a671ab)

Go back to the Set panel , and [reload set structure](Create-your-personal-set#manage-a-set) to set the card with good number


