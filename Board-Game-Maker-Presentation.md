# BoardGameMaker


Current Status: alpha Software
Technical Requirement: Kivy 1.9+, reportlab, xlr, openpyxl, pillow

## Presentation:

BoardGameMaker (BGM) is a tools whose main purpose are:
1) laying out image to create PDF either automaticaly or manually
2) creating and using template in order to generate image to be print in your PDF

### Layout fonction:
BGM primary function is to stack several pictures together and create PDF file ready for print, able to position cards & background for dual printing. It can also export & import full deck of card to XLS/CSV file.

### Templating Function: 
This template can either be created in a text file or through a GUI Designer. 
A template is made of several field, like image, svg, text,....

### Template Library:
Some templates are already included, like several Dice Template (allowing creation of D6, D8, D12 or Origami D6)

## ScreenCast

You'll find below a serie of screencast highlighting the most important features of the tools:

## Main Issues:

The software is hardly packaged at all.
The tools has hardly any documentation ! 
But, at some point, if someone is interested & is able to launch it, I'll be glad to work on these points.

## Installation & FAQ


At the initial startup, the tools will ask your for a base folder, where it will save template, deck & PDF. Just see it through the wizard screen & restart BGM. 

###Question: BGM does not start in my Mac

the BGM.app has been reported not to start after a double click. 
In this case, you'll have to:
1) start a Terminal
2) goes to the location where bgm.app lies
3) start its script directly:
 prompt>: cd /path/to/bgm.app  
 prompt>: ./bgm.app/Contents/Resources/script

You may have to go to your security preferences and allows for unsigned application launch

## Technical Requirement (when pulling code):

Requirement: Kivy 1.9, Reportlab, Pillow, openpyxl, xlr


http://opqopq.github.io/BoardGameMaker/


Hope you can find it useful

--OPQ

unzip, enter BGM folder and start bgm.exe
It should prompt you for a game folder, containing your pictures & project. Set it, close & relaunch bgm.exe
1  Thumb up tip Hide
Last edited Fri Nov 20, 2015 5:11 am (Total Number of Edits: 1)
 Posted Thu Nov 19, 2015 9:32 am
Add a Roll QuickReply QuickQuote Reply Quote Edit Delete
Olivier POYEN
(opqopq)
flag	msg	tools
Hi All,

I created a sample of screencast to display main functionnalities of BoardGameMaker. 
See the different links below, detailled one by one


Lesson 1: Creating a Dual Printing ready PDF from a series of standard Playing Card
http://screencast.com/t/iFUcKJiYQnlS

In this lesson, we will create a dual printing PDF from a serie of png file.
We have 54 pictures for the front, all in a folder, and a picture for the back. 
The results will be a PDF of 9 cards/page (standard size).
1  Thumb up tip Hide
 Posted Fri Nov 20, 2015 3:46 am
Add a Roll QuickReply QuickQuote Reply Quote Edit Delete
Olivier POYEN
(opqopq)
flag	msg	tools
Lesson 2: Customizing Format before printing
http://screencast.com/t/TabjEoOJV


In this lesson, we will simply change the ouput format of the card, to create a different PDF. Here, we make smaller card, so that more card can be found on pages.
  Thumb up tip Hide
 Posted Fri Nov 20, 2015 3:50 am
Add a Roll QuickReply QuickQuote Reply Quote Edit Delete
Olivier POYEN
(opqopq)
flag	msg	tools
Lesson 3: Changing quantity with CSV
http://screencast.com/t/8fDamY2Pf


Here, in this lesson, we will directly edit CSV file made from our last lesson to simply duplicate the deck size (twice each card)
  Thumb up tip Hide
 Posted Fri Nov 20, 2015 3:52 am
Add a Roll QuickReply QuickQuote Reply Quote Edit Delete
Olivier POYEN
(opqopq)
flag	msg	tools
Lesson 4: Customizing Layout
http://screencast.com/t/WF91sjuV5did

In this lesson, we will use the layout manager to create 2 big sized card and arrange the global layout, card by card.
  Thumb up tip Hide
 Posted Fri Nov 20, 2015 3:56 am
Add a Roll QuickReply QuickQuote Reply Quote Edit Delete
Olivier POYEN
(opqopq)
flag	msg	tools
Lesson 5: a simple Template
http://screencast.com/t/cgKGsksrS


Now we entere the more interesting features of BGM.
We will create a really simple template to simulate playing cards.
We have 4 pictures, displaying the 4 cards colors (spaces, heart,....)
The result is a yellow border card, with the color & rank, as text. 

Only one issue: the color of the text is white and does not match the color of the card. Let wait for next lesson for that !
  Thumb up tip Hide
 Posted Fri Nov 20, 2015 3:58 am
Add a Roll QuickReply QuickQuote Reply Quote Edit Delete
Olivier POYEN
(opqopq)
flag	msg	tools
Lesson 6: Advanced Template Feature (KV File)
http://screencast.com/t/zHagyXSOBF

In here, we will edit the template file (KV file) in order to make sure that the text color match the color of the card