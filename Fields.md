## BaseField

All Fields from BGM inherit from BaseField. They all share the following attributes:
### Position & Size Attributes:
* x,y, pos=(x,y): defining the postion of the Field, relative to the tempalte bottom left
* right, top: respectivly the right & the top of the Field
* width, height, size = (width,height)
* size_hint: a ratio of size of the template. This is automaticly computed by the Designer
* z: Define the order at which the Field is drawned on the template. The bigger z is, the latter is will be dran, meaning it will be rawn above other Fields of the same template.
* angle: rotate the Field by angle degree. Default to 0

### Generic parameters for Field

* editable: if False, Field won't be editable in Deck Screen. default to True
* name: name of the Field. Useful for advanced usage in template file but also needed if you want to edit it in Deck screen.
* printed: if False then the Field will be removed from the PDF creation. default to True
* default_attr: default_attr is the name of the attribute that should be editable in the deck editor (vs all in designer).
* vars: a dictionnary used for easier display of the template as a widget. In template File, just add some entry into vars (attrName, Editor) to have the desired entry in Deck Widget Tree

### Graphical Parameter
* bg_color: color that will paint the whole rectangle background of the Field. default to transparent black
* opacity: opacity of the field, on a range of 0 to 1. 0 is transparent.

## TextField

## Specific parameter
* text
*    autofit = BooleanProperty(False)
*    multiline = BooleanProperty(True)
* font
* font_size
* bold
* italic
* markup
*    max_font_size = NumericProperty()
*    min_font_size = NumericProperty()
* padding_x, padding_y
*    font_color = ListProperty([1,1,1,1])
*    halign_values = ['left','center','right','justify']
*    valign_values = ['bottom','middle','top']
* default_attr = "text"
* font = ListProperty(['DroidSans.ttf', 8,False, False])

## ImageField

### Specific Parameter
* source
* allow_stretch`
* keep_ratio
* default_attr = 'source'
* source_filters = ['*.jpg','*.gif','*.jpeg','*.bmp','*.png']

## RepeatField
* """x_func & y_func recognize row,col & index variable. They should emit a pos_hint value (between 0 & 1) that will be added to the current pos_hint"""
* allow_stretch = BooleanProperty(True)
* keep_ratio = BooleanProperty(False)
* count = NumericProperty(1)
* images= DictProperty()
* orientation = StringProperty('lr-tb'): orientation_values = ['lr-tb','tb-lr','bt-lr','lr-bt', 'random']
* x_func = StringProperty()
* y_func = StringProperty()
    target_ratio = ListProperty([1,1])
    angle_step = NumericProperty()


class ColorField(Field):
    "Display a color on a rectangle"
    rgba=ListProperty((1,1,1,1))
    attrs={'rgba': ColorEditor}
    default_attr = 'rgba'


class ImgChoiceField(Image, FloatField):
    "This widget will display an image base on a choice, helds in choices dict"
    choices = DictProperty()
    attrs = OrderedDict([('selection',ImgOptionEditor),('choices', ImageChoiceEditor),('allow_stretch', BooleanEditor), ('keep_ratio', BooleanEditor)])
    default_attr = 'selection'
    not_exported = ['image_ratio','texture', 'norm_image_size', 'scale','selection_values','source']
    selection = StringProperty()
 

class ColorChoiceField(Field):
    "This widget will display an image base on a choice, helds in choices dict"
    choices = DictProperty()
    attrs = OrderedDict([('selection', ColorOptionEditor),('choices', ColorChoiceEditor)])
    default_attr = 'selection'
    not_exported = ['selection_values', 'rgba']
    selection = StringProperty()
    selection_values = ListProperty()
    rgba=ListProperty((1,1,1,1))

class SymbolField(SymbolLabel, FloatField):
    source=StringProperty()
    default_attr = 'text'

class SubImageField(Field):
    default_attr = 'dimension'
    attrs = {"dimension": SubImageEditor}
    #Dimension is: source, x, y, width, height
    dimension = ListProperty(["", 0, 0, 1, 1])


class TransfoField(Field):#, Image):
    "Transform an image file thourgh different methods registered in img_xfos.py"
    default_attr = 'src'
    not_exported = ['texture', 'Image', 'norm_image_size']
   src = ObjectProperty()
    xfos = ListProperty()

class SvgField(Field):
    source = StringProperty()
    source_filters = ['*.svg']
    attrs = {'source': FileEditor}
    default_attr = 'source'


class ShapeField(Field):
    dash_length = NumericProperty()
    dash_offset = NumericProperty()
    line_width = NumericProperty(1)
    line_color = ListProperty([1,1,1,1])
    cap = StringProperty('round')
    cap_values = ['round','none','square']
    joint = StringProperty('round')
    joint_values = ["none", "miter", "bevel",'round']
    default_attr = 'line_width'

class SourceShapeField(ShapeField):
    skip_designer = True
    source = StringProperty(None)
    source_filters = ('*.png', '*.jpg', '*.jpeg', '*.gif')
    texture = ObjectProperty(None, allownone=True)
    texture_wrap = StringProperty()
    texture_wrap_values = ['repeat', 'mirrored_repeat', 'clamp_to_edge']
    attrs = {'source': FileEditor, 'texture_wrap': ChoiceEditor}
    default_attr = 'source'


class RectangleField(SourceShapeField):
    #A value of corner radius. Same for all corner. Might evolve to a multiple value later on
    corner_radius = NumericProperty(0)
    #inside_border: set to True if you want the border to be drawned inside the rectangle
    inside_border = BooleanProperty(False)
    attrs = {'corner_radius': AdvancedIntEditor, 'inside_border': BooleanEditor, 'fg_color': ColorEditor}
    fg_color = ListProperty([1,1,1,1])


class BorderField(RectangleField):
    "Draw 4 lines around parent"

    #Turn Auto COlor to yes if you want the border to adapt its color to the dominant color of it source image
    auto_color = BooleanProperty(False)
    attrs={'auto_color': BooleanEditor}

class GridField(ShapeField):
    cols = NumericProperty(5)
    rows = NumericProperty(5)
    attrs = {'cols': AdvancedIntEditor, 'rows': AdvancedIntEditor, 'images': ImageChoiceEditor}
    points = ListProperty()
    images = DictProperty()

class EllipseField(SourceShapeField):
    angle_start = NumericProperty(0)
    angle_end = NumericProperty(360)
    fg_color = ListProperty([1,1,1,1])
    attrs = OrderedDict([('fg_color', ColorEditor), ('angle_start', AdvancedIntEditor), ('angle_end', AdvancedIntEditor)])


class WireField(ShapeField):
    attrs = {'points': PointListEditor}
    default_attr = 'points'
    points = ListProperty()


class MeshField(SourceShapeField):
    attrs = {'points': PointListEditor, 'mode': ChoiceEditor}
    vertices = ListProperty()
    not_exported = ['vertices']
    points = ListProperty()
    mode = StringProperty('triangle_fan')
    mode_values = 'points', 'line_strip', 'line_loop', 'lines', 'triangle_strip', 'triangle_fan'


class PolygonField(SourceShapeField):
    #Mesh field with predefined points for regular polygon
    attrs = {'side': AdvancedIntEditor, 'angle_start': AdvancedIntEditor}
    side = NumericProperty(4)
    angle_start = NumericProperty(0)

class BezierField(ShapeField):
    #Unfilled Bezier
    attrs = {'points': PointListEditor}
    default_attr = 'points'
    points = ListProperty()



class MaskField(LinkedField):
    # Take a single field and apply a mask based on the source of the mesh
    texture = ObjectProperty(None, allownone=True)

    alpha = NumericProperty(1)

    attrs = {'points': PointListEditor, 'mode': ChoiceEditor}
    default_attr = 'points'
    vertices = ListProperty()
    not_exported = ['vertices']
    points = ListProperty()
    mode = StringProperty('triangle_fan')
    mode_values = 'points', 'line_strip', 'line_loop', 'lines', 'triangle_strip', 'triangle_fan'



class EffectField(EffectWidget, LinkedField):
    attrs = {'effects': EffectsEditor}
    default_attr = 'effects'

`