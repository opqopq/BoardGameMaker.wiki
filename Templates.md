# Gallery of Templates with explanation

This page details several exemplate template and hint what could be done with the templating engine.
Here will be detailled both BGM's Library Templates, available in each install, but also some examples templates

# Official Libray Templates

## box.kv
### Tuckbox

Create a tuckbox for card. 
The following input will be provided in the deck Screen/Edit Template Popup: card_width (default to 6.35cm), card_height (default to 8.8) and card_depth (default to 5cm).

On each of the template Fields, you can put a picture. 

###Mailer

Same as tuckbox above, but will create Mailer type boxes

## Dice.kv

### Origami

Create a dice side for origami dice, where an image can be added. Take dice_side in pixels as input

### D6

Create a D6 template, with place for each picture; The number will not actually be printed to PDF. 
take a dice side as input. default to 2 cm

### D8, D12

Same as D6, but for D8 & D12 dice


## Foil.kv
###Foil
For a given image (field named default), add a colorfield named foil above

##GreyScale.kv
###GreyScale

Transform the provided picture (named default) to greyscale

## pocketmode
### PocketMode

An A4 landscape page with 8 slots for 8 pictures, with the proper angle to use pocketmode folding
Do not forget to rotate the resulting image with deck screen/script

## rule.kv
### Rule
A very simple template with a background image, a autofit line for title & a large texte for rule


##Standup
### Standup

The standup template take in input a standup_height & a feet_depth. It create a ready to fold image of standup, while duplicating the front image you provide. 