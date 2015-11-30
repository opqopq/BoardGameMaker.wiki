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

This widget will display an image base on a choice, helds in choices dict

## Specific parameters
*    choices = DictProperty()
*    default_attr = 'selection'
*    selection = StringProperty()

## class SymbolField(SymbolLabel, FloatField):
*    source=StringProperty()
*    default_attr = 'text'

## class SubImageField(Field):
*    default_attr = 'dimension'
*    #Dimension is: source, x, y, width, height
*    dimension = ListProperty(["", 0, 0, 1, 1])


## class TransfoField(Field):#, Image):

Transform an image file thourgh different methods registered in img_xfos.py

*    default_attr = 'src'
*   src = ObjectProperty()
*    xfos = ListProperty()

## class SvgField(Field):
  *  source = StringProperty()
  *  default_attr = 'source'


## class ShapeField(Field):
This class is virtual: not directly usable. It defines the followings attributes:  

*  dash_length = NumericProperty()
 *   dash_offset = NumericProperty()
  *  line_width = NumericProperty(1)
   * line_color = ListProperty([1,1,1,1])
   * cap = StringProperty('round')
   * cap_values = ['round','none','square']
   * joint = StringProperty('round')
   * joint_values = ["none", "miter", "bevel",'round']
   * default_attr = 'line_width'

## class SourceShapeField(ShapeField):
A ShapeField with an image inside. Virtual Class
*    source = StringProperty(None)
 *   source_filters = ('*.png', '*.jpg', '*.jpeg', '*.gif')
  *  texture = ObjectProperty(None, allownone=True)
   * texture_wrap = StringProperty()
   * texture_wrap_values = ['repeat', 'mirrored_repeat', 'clamp_to_edge']
   * attrs = {'source': FileEditor, 'texture_wrap': ChoiceEditor}
   * default_attr = 'source'


## class RectangleField(SourceShapeField):
 * corner_radius: A value of corner radius. Same for all corner. Might evolve to a multiple value later on.         NumericProperty(0)
 *   #inside_border: set to True if you want the border to be drawned inside the rectangle
 *   inside_border = BooleanProperty(False)
 *   fg_color = ListProperty([1,1,1,1])


## class BorderField(RectangleField):
    "Draw 4 lines around parent"

   * #Turn Auto COlor to yes if you want the border to adapt its color to the dominant color of it source image
   * auto_color = BooleanProperty(False)
   
## class GridField(ShapeField):
   * cols = NumericProperty(5)
   * rows = NumericProperty(5)
   * points = ListProperty()
   * images = DictProperty()

## class EllipseField(SourceShapeField):
   * angle_start = NumericProperty(0)
   * angle_end = NumericProperty(360)
   * fg_color = ListProperty([1,1,1,1])
   

## class WireField(ShapeField):
   * default_attr = 'points'
   * points = ListProperty()


## class MeshField(SourceShapeField):
   * vertices = ListProperty()
   * not_exported = ['vertices']
   * points = ListProperty()
   * mode = StringProperty('triangle_fan')
   * mode_values = 'points', 'line_strip', 'line_loop', 'lines', 'triangle_strip', 'triangle_fan'


## class PolygonField(SourceShapeField):
    #Mesh field with predefined points for regular polygon
   * side = NumericProperty(4)
   * angle_start = NumericProperty(0)

## class BezierField(ShapeField):
    #Unfilled Bezier
   * default_attr = 'points'
   * points = ListProperty()

## class MaskField(LinkedField):
     Take a single field and apply a mask based on the source of the mesh
    
    * alpha = NumericProperty(1)

*    default_attr = 'points'
 *   vertices = ListProperty()
  *  not_exported = ['vertices']
   * points = ListProperty()
    * mode = StringProperty('triangle_fan')
    * mode_values = 'points', 'line_strip', 'line_loop', 'lines', 'triangle_strip', 'triangle_fan'

## class EffectField(EffectWidget, LinkedField):
   * default_attr = 'effects'

