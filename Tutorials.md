# Tutorial 1: ReCreating Rainbow Deck

__apply to version__: v0.2

The [Rainbow Deck](https://boardgamegeek.com/boardgame/59655/rainbow-deck) is made of 162 cards, 12 suits of 13 Rank(/color). Plus each card display a letter, uppercase, looping on them.

In this tutorial, we will build a Template & a script for recreate the Rainbow deck easily.  


Here is the look of the created image:  
![Red image with value 1](http://i.imgur.com/Qo1cXlc.png)

Here a screenshoot of a page on the resulting PDF:  ![Page Result](http://i.imgur.com/9WI7hxF.png)

## Template Part
Here is the complete KV file with lots of comments. This KV file has been completely created through the Designer Screeen, except for the comment. 

As you can see, this template define the following fields that can be modified by the End User: 
* "color", for which a color can be set.
* 'letter' for which a text can be set.
* 'value' for which a text can be set. It will holds the numeric value of the card  



Rainbow.kv:  

        #Creation of a template called Rainbow. 
        # All template name should be uppercase and be followed by @BGTemplate
	<Rainbow@BGTemplate>: 
		bg_color: 1.00, 1.00, 1.00, 1.00  # Set background color of the templae to while

		ColorField: #Bottom color field, named color
			id: color
			rgba: 1.00, 0.10, 0.10, 1.00
			size_hint: (1.0, 0.3)

		ColorField: #Top color field, without name => won't be editable in the Deck Screen
			rgba: color.rgba  # in here, we directly copy the color (parameter rgba) of the field called color above
			pos_hint: {'y': 0.7, 'x': 0.0}
			size_hint: (1.0, 0.3)

		EllipseField: #A white ellipse that will be pasted over the 2 color fields
			z: 1 # with this line, ellipse will be painted above the 2 color fields
			pos_hint: {'y': 0.09, 'x': 0.0}
			size_hint: (1.0, 0.79)

		TextField: # the main & central text field, called value
			color: 1.00, 1.00, 0.33, 1.00
			pos_hint: {'y': 0.32, 'x': 0.27}
			multiline: False
			valign: "middle"
			autofit: True
			font_color: color.rgba #let retake color's COLOR
			id: value
			halign: "center"
			z: 3

		TextField: # here we create a shadow of the value textfield
			color: 0.00, 0.00, 0.00, 1.00
			text: value.text
			pos_hint: {'y': 0.31, 'x': 0.28}
			multiline: False
			valign: "middle"
			editable: False
			autofit: True
			id: shadow
			z: 2
			font_size: 22.00
			halign: "center"
			font_color: 0.00, 0.00, 0.00, 1.00

		TextField: #Upper left number value, where we copy the text value
			text: value.text
			pos_hint: {'y': 0.84, 'x': 0.0}
			size_hint: (0.23, 0.16)
			multiline: False
			valign: "middle"
			autofit: True
			font_size: 12.00
			halign: "center"

		TextField: # Lower right text value, still copying the text value as soon as it changes
			text: value.text
			pos_hint: {'y': 0.0, 'x': 0.78}
			size_hint: (0.22, 0.16)
			multiline: False
			valign: "middle"
			autofit: True
			font_size: 11.00
			halign: "center"

		TextField: # the lower left text field containing the letters
			id: letter
			autofit: True
			halign: "center"
			multiline: False
			valign: "middle"
			size_hint: (0.23, 0.16)

		TextField: # the upper right text field containing also the same text as above
			text: letter.text
			pos_hint: {'y': 0.84, 'x': 0.77}
			size_hint: (0.23, 0.16)
			multiline: False
			valign: "middle"
			editable: False
			autofit: True
			id: letter-copy
			font_size: 13.00
			halign: "center"


## Scripts Part

Pasted the following code into the scripts screen & execute to have the whole Deck added to the stack. 
If the loop are quite fast, there is a more lenghty loop to refresh ALL the pictures that takes some time.
We assume that you have a folder name tmp in your GAMEPATH, containing the template defined above, saved as Rainbow.kv

rainbow.py

```python
from itertools import cycle
# ascii_uppercase in a standard string in python with all letters in uppercase as a list.
from string import ascii_uppercase
# the ENV variable have links to the most important part of the application for scripting
from conf import ENV
colors = ['red','pink','orange','yellow','lightgreen','green','blue','lightblue','purple','orchid', 'black','grey','fuchsia']
# Using the cycle standard function, we create an infinite loop that yield all uppercase letter
letters = cycle(ascii_uppercase)
    
for color in colors: #looping on all colors definied above     
  for value in range(1,13): #looping on value from 1 to 12
      s = ENV['StackPart']() # create an empty stackpart
      letter = letters.next() # gather the next letter
      # Here, we setup the different value for our template
      s.values = {'color': color, 'value': str(value), 'letter': letter }
      #Set the template for this stackpart
      s.template = '@tmp\\Rainbow.kv'
      # Add the stackpart to the stack
      ENV['stack'].add_part(s)
#Force a picture refresh
ENV['stack'].refresh()

```


# Tutorial 2 : A Standard Playing card Deck

Here we copy the template used in the screencast. 
The only specfic feature of this template is the font_color of the central textfield, which change depending on the color on the card ('red' for heart & diamond, 'black' for spade & club) 

Results:

5 of Heart :  

![5 of Heart](http://i.imgur.com/ecCTsWM.png)

9 of Club:  

![9 of club](http://i.imgur.com/phu04XB.png)


```
<Pcards@BGTemplate>:
	bg_color: 'white'

	ImgChoiceField:
		selection: "pique"
		id: color
		pos_hint: {'y': 0.11, 'x': 0.29}
		choices: {'pique': 'BGM Examples\\Template\\pique.png', 'carreau': 'BGM Examples\\Template\\carreau.png', 'trefle': 'BGM Examples\\Template\\trefle.png', 'coeur': 'BGM Examples\\Template\\coeur.png'}

	TextField:
		id: rank
		color: 0.00, 0.00, 0.00, 1
		autofit: True
		pos_hint: {'y': 0.52, 'x': 0.29}
		halign: "center"
		multiline: False
		font_color: 'red' if color.selection in ('coeur','carreau') else 'black'

	BorderField:
		line_color: rank.color
		size_hint: (1.0, 1.0)
		line_width: 5
		fg_color: 0,0,0,0
		corner_radius: 4
```