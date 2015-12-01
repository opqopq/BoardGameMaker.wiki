# Concepts in Board Game Maker


## Creating PDF
The primay goal of BoardGameMaker(BGM) is to create ready to print PDF of your boardgame Element.  

To do so, you'll have to:

1. Select pictures that you want printed
1. Add them to the [[STACK|STACK]]
1. Define a fit format used by your pictures on PDF, or using the defualt one (6.35cmx8.8cm standard playcards)
1. Optionnaly Layout or use an automatic layout algorithm
1. Create PDF

## Stack
The main _STACK_ is made of StackParts. Each StackPart points to either a picture path or a Template
When editing a StackPart in the Stack on Deck Screen, you can:
* change the quantity of image of this stackpart
* change whether this part should be considered front (recto) or back (verso)
* when editing a template, you can change any values that have been considered writable by template designer

Behind the scene, StackPart keeps track of their quantity, a template path if any, a picture path if any and all values that will modifiy the template when the templating engine will process the stackpart.

## Dual Printing

When creating a PDF, BGM arrange all your stackparts in 2 groups: front & back. The, BGM maps each front with its corresponding back, in the order you inserted them. This means that the First front in the stack will match the first back in the stack. 

## Fit Format

By default, a fit format is defined in BGM. It is 6.35cmx8.8cm. When inserting a part into the stack, there are 3 ways the size of this part on the PDF can be evaluated:
* either the options 'FORCE_FIT_FORMAT' has been selected. In this case, the FIT_FORMAT (default 6.35x8.8) will be used
* if not, then if the stackpart is a template, the size of the template will be used
* if not forced & not a template, then BGM will try to see a some script has modified the representation of the stackpart (like a specific resize). In this case, it will use the size of the modified image
* if none of these cases (like, for exemple, a stackpart pointing on a picture), then the fit_format will be used

## Layout Rules

By Default, when creating a PDF, the following rules are applied by BGM:
* either the FORCE_FIT_FORMAT options has been selected; In this case, all image will be considered front or back, but with a fit_format size. They will be placed automaticly.
* or the stackpart ALL have layout information. Layout information can be setup & exported in the Layout Screen. In this case, the layout information will be used
* or the stackpart ALL have the same size. In this case, the stackpart will be automaticaly placed but using the size of the stackpart as the fit format
* or the stackpart do not have all the same size. In this case, BGM will automaticaly sort all the images and try its best to arrange them on PDF in order to minimize the number of pages