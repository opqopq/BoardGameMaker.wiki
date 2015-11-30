### BaseField

All Fields from BGM inherit from BaseField. They all share the following attributes:
### Position & Size Attributes:
* x,y, pos=(x,y): defining the postion of the Field, relative to the tempalte bottom left
* right, top: respectivly the right & the top of the Field
* width, height, size = (width,height)
* size_hint: a ratio of size of the template. This is automaticly computed by the Designer
* z: Define the order at which the Field is drawned on the template. The bigger z is, the latter is will be dran, meaning it will be rawn above other Fields of the same template.

    # Shown is false when we don't want the template params to be showed in the deck panel
    editable = BooleanProperty(True)
    # True if we are in designer mode. If yes, I'm movable/scalable & rotatable
    designed = BooleanProperty(False)

    #angle of rotation, centered on my center
    angle = NumericProperty(0)
    bg_color= ListProperty([0, 0, 0, 0])
    name = StringProperty()
    #Attributes that are only used in designed mode
    attrs=OrderedDict([
            ("name",TextEditor), ('x', MetricEditor), ('y', MetricEditor), ('z', AdvancedIntEditor), ('width', MetricEditor),('height',MetricEditor), ('size_hint', SizeHintEditor), ('pos_hint', PosHintEditor),
            ('opacity', AdvancedRangeEditor), ('angle',AdvancedIntEditor), ('bg_color',ColorEditor),('editable', BooleanEditor), ('printed', BooleanEditor), ('default_attr', ChoiceEditor), ("styles", StyleEditor)
    ])
    #Default Attr is the name of the attribute that souhld be editable in the deck editor (vs all in designer). Several one, if a list
    default_attr = ""
    #List of attr name for this class that should not be exported from designer
    not_exported = ['template', "directives", "code_behind", 'sel_radius', 'cls',
                    'focus','focused', 'width','height','parent','designed','children',
                    'selected','right','border_point','hovered', 'top','center','center_x','center_y','x','y',
                    'texture', 'texture_size', 'Type', 'size_hint_x','size_hint_y',
                    #Stuff from contextnehavior
                    '_requested_keyboard','keyboard','_keyboard',
                    ]

    #This one are used for easier display of the template as a widget
    #In KV File, just add some entry into vars (attrName, Editor) to have the desired entry in Deck Widget Tree
    vars = DictProperty()

    #Styles: dynaic list of appliyed style. .KLass kv file rules
    styles = ListProperty()

    #Black list: as params, this set aggregats the not_exported info from base classes
    black_list = set(not_exported)

    #Menu is an ordered dict  listing which attributes needs to be in which sub tree for editors
    #_menu work for current instance
    # menu aggregate parent info
    _menu = OrderedDict([('Object',['name','editable','printed','default_attr']),("Shape",['x','y','z','width','height','size_hint', 'pos_hint','opacity','angle','bg_color'])])

    Type = 'Field'

    #place to hold all kv codes from designeer
    code_behind = DictProperty()

    #Includes all the directives, like import or set.
    directives = ListProperty()

    #Pointer to the template we are part of. easier for evaluating context of a template
    template = ObjectProperty()

    #Boolean to remove field right beffore printing.
    printed = BooleanProperty(True)

class TextField(Label, FloatField):
    autofit = BooleanProperty(False)
    multiline = BooleanProperty(True)
    max_font_size = NumericProperty()
    min_font_size = NumericProperty()
    font_color = ListProperty([1,1,1,1])
    halign_values = ['left','center','right','justify']
    valign_values = ['bottom','middle','top']
    attrs = OrderedDict([
        ('text', RichTextEditor), ('autofit', BooleanEditor), ('multiline', BooleanEditor),
        ('font_color', ColorEditor),
        ('halign',ChoiceEditor), ('valign', ChoiceEditor),
        ('font', FontChoiceEditor) , ('markup', BooleanEditor),
        ('max_font_size', IntEditor), ('min_font_size', IntEditor),
        ('padding_x', IntEditor), ('padding_y', IntEditor)
    ])
    # ('font_size', IntEditor), ('font_name', FontChoiceEditor), ('bold', BooleanEditor),  ('italic', BooleanEditor)])
    default_attr = "text"

    not_exported = ['static_font_size', 'font', 'text_size', '_single_line_text', 'max_lines']
    font = ListProperty(['DroidSans.ttf', 8,False, False])

class ImageField(Image, FloatField):
    attrs = OrderedDict([('source', FileEditor), ('allow_stretch', BooleanEditor), ('keep_ratio', BooleanEditor)])
    not_exported = ['image_ratio', 'texture', 'norm_image_size', 'scale', 'texture_size']
    default_attr = 'source'
    source_filters = ['*.jpg','*.gif','*.jpeg','*.bmp','*.png']

class RepeatField(FloatField):
    """x_func & y_func recognize row,col & index variable. They should emit a pos_hint value (between 0 & 1) that will be added to the current pos_hint"""
    allow_stretch = BooleanProperty(True)
    keep_ratio = BooleanProperty(False)
    count = NumericProperty(1)
    images= DictProperty()
    orientation = StringProperty('lr-tb')
    orientation_values = ['lr-tb','tb-lr','bt-lr','lr-bt', 'random']
    x_func = StringProperty()
    y_func = StringProperty()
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