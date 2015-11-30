## BaseField

All Fields from BGM inherit from BaseField. They all share the following attributes:

### Position & Size Attributes:
* _x_,_y_, _pos_=(x,y): defining the postion of the Field, relative to the tempalte bottom left
* _right_, _top_: respectivly the right & the top of the Field
* _width_, _height_, _size_ = (width,height): the size of the object. Can be either save as number for pixels or as centimeter. For exemple: width: cm(5) # means 5 centimeters. Default to 100 pixels
* _size_hint_: a ratio of size of the template. This is automaticly computed by the Designer
* _z_: Define the order at which the Field is drawned on the template. The bigger z is, the latter is will be dran, meaning it will be rawn above other Fields of the same template.
* _angle_: rotate the Field by angle degree. Default to 0

### Generic parameters for Field

* _editable_: if False, Field won't be editable in Deck Screen. default to True
* _name_: name of the Field. Useful for advanced usage in template file but also needed if you want to edit it in Deck screen.
* _printed_: if False then the Field will be removed from the PDF creation. default to True
* _default_attr_: default_attr is the name of the attribute that should be editable in the deck editor (vs all in designer).
* _vars_: a dictionnary used for easier display of the template as a widget. In template File, just add some entry into vars (attrName, Editor) to have the desired entry in Deck Widget Tree

### Graphical Parameter
* _bg_color_: color in rgba format (where each component is between 0 and 1)  that will paint the whole rectangle background of the Field. default to transparent black: 0,0,0,0
* _opacity_: opacity of the field, on a range of 0 to 1. 0 is transparent.

## TextField

A Field whose purpose is to display some text

### Specific parameter
* _text_ : text displayed by the field. Accept unicode.
* _autofit_: auto growth the font_size, within the boundary of max_font_size/min_font_size, to cover the maximum Field space
* _multiline_: set to False if you the text to be put on one_line. Automaticly set to False when autofit becomes True
* font
* _font_size_: size of the font
* _bold_: set to True if you want the bold font to be used for your text
* _italic_: set to True if you want the Italic font to be used for your text
* _markup_: if True, then BG Markup are interpreted. See :[Kivy Reference](http://kivy.org/docs/api-kivy.core.text.markup.html)
* _max_font_size_: Maximum font_size when autofit is set to True
* _min_font_size_: Minimum font_size when autofit is set to True
* _padding_x_, _padding_y_: pixel padding for text
* _font_color_: color of the text. Can be either a name ('red','blue') or a list in RGBA format. Default to white: 1,1,1,1
* _halign_: Text Horizontal alignement: can be one of ['left','center','right','justify']
* _valign_: Text vertical alignement: can be one of ['bottom','middle','top']
* _default_attr_: "text"
* font: a list detailling path to TTF file, font_size, bold & italic. Default to: ['DroidSans.ttf', 8,False, False]

## ImageField

A Field whose purpose is to display an Image.

### Specific Parameter
* _source_: Path of the image. Can be relative to either the GAMEPATH or the path of the template.kv file, once saved.
* _allow_stretch_: set to True if you want the picture to growth within the Field area
* _keep_ratio_: set to False if picture is to growth without respecting its initial ratio
* _default_attr_: 'source'

## ImgChoiceField
 
This widget will display an image base on a choice, helds in choices dict.
It allows the user, in the Deck Screen, to only select a name in a combo widget to display a picture.

### Specific Parameter
* _choices_: dictionnary with all pictures mapping. Map a name with a path.
* _keep_ratio_: same as ImageField
* _allow_stretch_: same ias ImageField
* _default_attr_: 'selection'
* _selection_: name of the current & default selection 

## RepeatField

A Field whose purpose is to repeatidly display one or more image, in cycle. Position can be grid-like or random based.

### Specific parameter
* _x_func_ & _y_func_: fonction that will be interpreted beforce placing each repeated image. They take in input the following variables: row,col & index (index of the repeated images). They should emit a pos_hint value (between 0 & 1) that will be added to the current pos_hint
* _allow_stretch_: same as ImageField
* _keep_ratio_: same as ImageField
* _count_: Number of pictures to display. Default to 1
* _images_: Dictionnary of images to display. RepeatField will cycle in this dictionnary
* _orientation_: orientation of the repeat images. Can be one of: ['lr-tb','tb-lr','bt-lr','lr-bt', 'random']. Default to 'lr-tb'
* _target_ratio_: space that should take the repeated image, in proportion relative to template. default to (1,1) (which means 100% width/100% height)
* _angle_step_: step angle in degree that will be added to each repeted images angle

## ColorField

Display a color in the field area.

### Specific parameter:
*  _rgba_: color that will be displayed. Can be either named or in RGBA format. Default to white: (1,1,1,1)
* _default_attr_: 'rgba'

## ColorChoiceField

This widget will display a color base on a choice, helds in choices dict.
Similar to ImageChoiceField, but with color

## Specific parameters
*    _choices_: dictionnary linking name and a color.
*    _default_attr_ : 'selection'
*    selection: name of the default or current selection

## SymbolField:

Status: BETA. Not tested in a long time.
The SymbolField is a textfield which allows the replacement of certains character or markup with some images. 

*    source:
*    _default_attr_: 'text'

## SubImageField:
* _default_attr_: 'dimension'
* _dimension_: Dimension is a list containing: source of the parent picture, x ratio at which the capures begin, y ratio at which the captures begin, width ratio of the capture, height ratio of the capture

## class TransfoField:

Transform an image file thourgh different methods registered in img_xfos.py

* _default_attr_: 'src'
*  _src_: src is either the path of an image or the name of another Field
*  _xfos_: list of function name. Each of these take a PIL Image and should emit a PIL Image. Some examples can be found in the img_xfos.py file.

## SvgField:

Just like a ImageField, but load svg
*  _source_: path of the svg file
*  _default_attr_ = 'source'


## ShapeField:

This class is virtual: not directly usable. It defines the followings attributes:  

*  _dash_length_: length of the dash of the line surrounding current shape. Default to 0
*  _dash_offset_: offset of the dash of the line surrounding current shape. default to 0
*  _line_width_: Width in pixels of the line surrounding current shape. Default to 1
* _line_color_: color of the line surrounding current shape. default to White: 1,1,1,1
For the following one, directly read refreence on kivy site: [Line Refernce](http://kivy.org/docs/api-kivy.graphics.vertex_instructions.html?highlight=line#kivy.graphics.vertex_instructions.Line)
* cap = StringProperty('round')
* cap_values = ['round','none','square']
* joint = StringProperty('round')
* joint_values = ["none", "miter", "bevel",'round']
* default_attr = 'line_width'

## SourceShapeField(ShapeField):
A ShapeField with an image inside. Virtual Class
* _source_: source path of the image
* _texture_wrap_: method used for the image texture beyond its limit. can be one of:['repeat', 'mirrored_repeat', 'clamp_to_edge']
* _default_attr_ :'source'


## RectangleField(SourceShapeField):
 * corner_radius: A value of corner radius. Same for all corner. Might evolve to a multiple value later on.Default to 0
 * _inside_border_: set to True if you want the border to be drawned inside the rectangle
 * _fg_color_: front color of the shape. Needed for any image display. Default to white: 1,1,1,1


## class BorderField(RectangleField):
 
Basically, it the same as a rectanglefield, but with to auto_color option.

* _auto_color_: set to True if you want the software to automaticly determine the dominant colors in current source and use it for border. See the standup.kv template from library for an example of that
   
## GridField(ShapeField):
Allow the display of a grid of line. At some point, it will be able to also display images in the cell, but it does not works. Insted, use RepeatField.

* _cols_ : NumericProperty(5)
* _rows_ : NumericProperty(5)
* _images_ : DictProperty()

## EllipseField(SourceShapeField):

An ellipse shape within the Field area. Can contain a picture (source)
* _angle_start_: start angle for the ellipse. Default to 0
* _angle_end_: end angle for the ellipse. default to 360.
* _fg_color_: front color applied to the image. default to white: 1,1,1,1


## class WireField(ShapeField):
Define a wire within the area
   * default_attr = 'points'
   * points = list of coordonate ratio for the points (like 0,0,1,0,1,1,0,1,0,0 for a complete border)

## MeshField(SourceShapeField):
Define a mesh within the area. Mesh can contain a picture (source)
 * vertices = ListProperty()
 * points = ListProperty()
 * mode: mode for the mesh. Can be one of: 'points', 'line_strip', 'line_loop', 'lines', 'triangle_strip', 'triangle_fan'. default to triangle_fan

## PolygonField(SourceShapeField):

Mesh field with predefined points for regular polygon
* _side_: number of side of the regular polygon. default to 4 (square)
* _angle_start_: start angle within the fiead area

## BezierField(ShapeField):
 Unfilled Bezier shape, similar to WireFrameField

 * _default_attr_ = 'points'
 * _points_ = ListProperty()

## class MaskField(LinkedField):

Take a single field and apply a mask based on the source of the mesh
Status: ALPHA. Does it even work ?   
  
* alpha = NumericProperty(1)
*    default_attr = 'points'
*   vertices = ListProperty()
* points = ListProperty()
* mode: mesh mode. Simlar to MeshField

## EffectField(EffectWidget, LinkedField):
   
open gl shader instruction, applied to the image. 
Status: BETA
* _default_attr_: 'effects'
