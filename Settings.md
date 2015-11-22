# Settings Screen

## ScreenShot
![Settings Screenshoot](https://raw.githubusercontent.com/opqopq/BoardGameMaker/master/img/settings.png)

The following settings are available. They do not need a restart, except for the gamepath folder. 

## Section Path:
### gamepath 

gamepath points to a folder where you'll save your project. 
When saving deck file or template file, any path to an image is made relative to the gamepath folder. 


### last_file 

Name & path of the last deck openeg by BGM. It will be reopened by default at startup.

## Export
###format 

Export format for deck file. Can be either CSV or XLSX. BGM is able to read/write XSLX file even on OSX platform. 

## Startup

### load_tmpl_lib

Preload default template library. 
Subject to removal in future release

### startup_tips 

Show or hide startup tips on startup. 

## Print

### format

Export format for image. Can be either png or jpg.

### autocsv

If selected, BGM will automaticly creating a deck file when creating a PDF file.
WARNING: this may overwrite any existing deck with the same name as the PDF file.

### draw_cut_rect

Set tu True if you want all the part of the PDF file being surrounded by a cut mark rectangle.

## Layout

### force_fit_format

If set to True, the fit format defined in layout screen or Main screen will be used for any pictures size, even template.

## Card

### width, height

Define the default size of a card, or a element in the deck, in centimeter.

## Designer
### overwrite_saved_tmpl 

If set to True, directly overwrite the template on save

### tmpl_relative_size_pos

If set to True, size & pos of field in template will be saved as relative components.

### tmpl_relative_gamepath

If set to True, all path from fields in template will be saved as relative to gamepath folder.

### save_in_cm

If set to True, when applicable, size & pos will be saved in centimeter.

## Page

Define the dimension of the standard page in centimeter, when creating a layout. 

### width = 21.0, height = 29.7
### Left, right, bottom, top

These four components defined the border of the page, where nothing should be printed.
Unit: centimeter.
* left = 0.8
* right = 0.8
* bottom = 1.0
* top = 1.0

