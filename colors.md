# Colors

This help page aims to cover two aspects of mi-ide's syntax highlighting engine:

- How to create colorschemes and use them
- How to create syntax files to add to the list of languages mi-ide can highlight

My best recommendation is to open the files : **default.micro** and **perl.yalm**
those files have plenty of examples on how to create a very extensive syntax highlighting

## Colorschemes

To change your colorscheme, press Ctrl-E in mi-ide to bring up the command
prompt, and type:
```
set colorscheme solarized
```
(or whichever colorscheme you choose).

mi-ide comes with a number of colorschemes by default. Here is the list:

### 256 color

These should work and look nice in most terminals. I recommend these
themes the most.

* `monokai`: this is the monokai colorscheme; you may recognize it as Sublime
  Text's default colorscheme. It requires true color to look perfect, but the
  256 color approximation looks very good as well. It's also the default
  colorscheme.
* `zenburn`
* `gruvbox`
* `darcula`
* `twilight`
* `railscast`
* `bubblegum`: a light colorscheme

### 16 color

These may vary widely based on the 16 colors selected for your terminal.

* `simple`: this is the simplest colorscheme. It uses 16 colors which are set by
  your terminal
* `solarized`: You should have the solarized color palette in your terminal to use this colorscheme properly.
* `cmc-16`
* `cmc-paper`: cmc-16, but on a white background. (Actually light grey
  on most ANSI (16-color) terminals)
* `geany`: Colorscheme based on geany's default highlighting.

### True color

These require terminals that support true color and require `MICRO_TRUECOLOR=1` (this is an environment variable).

* `solarized-tc`: this is the solarized colorscheme for true color.
* `atom-dark-tc`: this colorscheme is based off of Atom's "dark" colorscheme.
* `cmc-tc`: A true colour variant of the cmc theme.  It requires true color to
  look its best. Use cmc-16 if your terminal doesn't support true color.
* `gruvbox-tc`: The true color version of the gruvbox colorscheme
* `github-tc`: The true color version of the Github colorscheme

### Monochrome

You can also use `monochrome` if you'd prefer to have just the terminal's default
foreground and background colors. Note: This provides no syntax highlighting!

## Creating a Colorscheme

mi-ide's colorschemes are also extremely simple to create.

They are only about 18-30 lines in total.

Basically to create the colorscheme you need to link highlight groups with
actual colors. This is done using the `color-link` command.

For example, to highlight all comments in green, you would use the command:

```
color-link comment "green"
```

Background colors can also be specified with a comma:

```
color-link comment "green,blue"
```

This will give the comments a blue background.

If you would like no foreground you can just use a comma with nothing in front:

```
color-link comment ",blue"
```

You can also put bold, or underline in front of the color:

```
color-link comment "bold red"
```

---

There are three different ways to specify the color.

Color terminals usually have 16 colors that are preset by the user. This means
that you cannot depend on those colors always being the same. You can use those
colors with the names `black, red, green, yellow, blue, magenta, cyan, white`
and the bright variants of each one (brightblack, brightred...).

Then you can use the terminals 256 colors by using their numbers 1-256 (numbers
1-16 will refer to the named colors).

If the user's terminal supports true color, then you can also specify colors
exactly using their hex codes. If the terminal is not true color but mi-ide is
told to use a true color colorscheme it will attempt to map the colors to the
available 256 colors.

Generally colorschemes which require true color terminals to look good are
marked with a `-tc` suffix and colorschemes which supply a white background are
marked with a `-paper` suffix.

---

Here is a list of the colorscheme groups that you can use:

* default (color of the background and foreground for unhighlighted text)
* comment
* identifier
* constant
* statement
* symbol
* preproc
* type
* special
* underlined
* error
* todo
* statusline (Color of the statusline)
* tabbar (Color of the tabbar that lists open files)
* indent-char (Color of the character which indicates tabs if the option is
  enabled)
* line-number
* gutter-error
* gutter-warning
* cursor-line
* current-line-number
* color-column
* ignore
* divider (Color of the divider between vertical splits)

Colorschemes must be placed in the `~/.config/mi-ide/colorschemes` directory to
be used.

---

In addition to the main colorscheme groups, there are subgroups that you can
specify by adding `.subgroup` to the group. If you're creating your own custom
syntax files, you can make use of your own subgroups.

If mi-ide can't match the subgroup, it'll default to the root group, so  it's
safe and recommended to use subgroups in your custom syntax files.

For example if `constant.string` is found in your colorscheme, mi-ide will us
that for highlighting strings. If it's not found, it will use constant instead.
mi-ide tries to match the largest set of groups it can find in the colorscheme
definitions, so if, for examle `constant.bool.true` is found then mi-ide will use
that. If `constant.bool.true` is not found but `constant.bool` is found mi-ide
will use `constant.bool`. If not, it uses `constant`.

Here's a list of subgroups used in mi-ide's built-in syntax files.

* comment.bright (Some filetypes have distinctions between types of comments)
* constant.bool
* constant.bool.true
* constant.bool.false
* constant.number
* constant.specialChar
* constant.string
* constant.string.url
* identifier.class (Also used for functions)
* identifier.macro
* identifier.var
* preproc.shebang (The #! at the beginning of a file that tells the os what
  script interpreter to use)
* symbol.brackets (`{}()[]` and sometimes `<>`)
* symbol.operator (Color operator symbols differently)
* symbol.tag (For html tags, among other things)
* type.keyword (If you want a special highlight for keywords like `private`)

In the future, plugins may also be able to use color groups for styling.

- - -

**Listo of available colors and there names**

    ColorBlack:                #000000,
    ColorMaroon:               #800000,
    ColorGreen:                #008000,
    ColorOlive:                #808000,
    ColorNavy:                 #000080,
    ColorPurple:               #800080,
    ColorTeal:                 #008080,
    ColorSilver:               #C0C0C0,
    ColorGray:                 #808080,
    ColorRed:                  #FF0000,
    ColorLime:                 #00FF00,
    ColorYellow:               #FFFF00,
    ColorBlue:                 #0000FF,
    ColorFuchsia:              #FF00FF,
    ColorAqua:                 #00FFFF,
    ColorWhite:                #FFFFFF,
    Color16:                   #000000, // black
    Color17:                   #00005F,
    Color18:                   #000087,
    Color19:                   #0000AF,
    Color20:                   #0000D7,
    Color21:                   #0000FF, // blue
    Color22:                   #005F00,
    Color23:                   #005F5F,
    Color24:                   #005F87,
    Color25:                   #005FAF,
    Color26:                   #005FD7,
    Color27:                   #005FFF,
    Color28:                   #008700,
    Color29:                   #00875F,
    Color30:                   #008787,
    Color31:                   #0087Af,
    Color32:                   #0087D7,
    Color33:                   #0087FF,
    Color34:                   #00AF00,
    Color35:                   #00AF5F,
    Color36:                   #00AF87,
    Color37:                   #00AFAF,
    Color38:                   #00AFD7,
    Color39:                   #00AFFF,
    Color40:                   #00D700,
    Color41:                   #00D75F,
    Color42:                   #00D787,
    Color43:                   #00D7AF,
    Color44:                   #00D7D7,
    Color45:                   #00D7FF,
    Color46:                   #00FF00, // lime
    Color47:                   #00FF5F,
    Color48:                   #00FF87,
    Color49:                   #00FFAF,
    Color50:                   #00FFd7,
    Color51:                   #00FFFF, // aqua
    Color52:                   #5F0000,
    Color53:                   #5F005F,
    Color54:                   #5F0087,
    Color55:                   #5F00AF,
    Color56:                   #5F00D7,
    Color57:                   #5F00FF,
    Color58:                   #5F5F00,
    Color59:                   #5F5F5F,
    Color60:                   #5F5F87,
    Color61:                   #5F5FAF,
    Color62:                   #5F5FD7,
    Color63:                   #5F5FFF,
    Color64:                   #5F8700,
    Color65:                   #5F875F,
    Color66:                   #5F8787,
    Color67:                   #5F87AF,
    Color68:                   #5F87D7,
    Color69:                   #5F87FF,
    Color70:                   #5FAF00,
    Color71:                   #5FAF5F,
    Color72:                   #5FAF87,
    Color73:                   #5FAFAF,
    Color74:                   #5FAFD7,
    Color75:                   #5FAFFF,
    Color76:                   #5FD700,
    Color77:                   #5FD75F,
    Color78:                   #5FD787,
    Color79:                   #5FD7AF,
    Color80:                   #5FD7D7,
    Color81:                   #5FD7FF,
    Color82:                   #5FFF00,
    Color83:                   #5FFF5F,
    Color84:                   #5FFF87,
    Color85:                   #5FFFAF,
    Color86:                   #5FFFD7,
    Color87:                   #5FFFFF,
    Color88:                   #870000,
    Color89:                   #87005F,
    Color90:                   #870087,
    Color91:                   #8700AF,
    Color92:                   #8700D7,
    Color93:                   #8700FF,
    Color94:                   #875F00,
    Color95:                   #875F5F,
    Color96:                   #875F87,
    Color97:                   #875FAF,
    Color98:                   #875FD7,
    Color99:                   #875FFF,
    Color100:                  #878700,
    Color101:                  #87875F,
    Color102:                  #878787,
    Color103:                  #8787AF,
    Color104:                  #8787D7,
    Color105:                  #8787FF,
    Color106:                  #87AF00,
    Color107:                  #87AF5F,
    Color108:                  #87AF87,
    Color109:                  #87AFAF,
    Color110:                  #87AFD7,
    Color111:                  #87AFFF,
    Color112:                  #87D700,
    Color113:                  #87D75F,
    Color114:                  #87D787,
    Color115:                  #87D7AF,
    Color116:                  #87D7D7,
    Color117:                  #87D7FF,
    Color118:                  #87FF00,
    Color119:                  #87FF5F,
    Color120:                  #87FF87,
    Color121:                  #87FFAF,
    Color122:                  #87FFD7,
    Color123:                  #87FFFF,
    Color124:                  #AF0000,
    Color125:                  #AF005F,
    Color126:                  #AF0087,
    Color127:                  #AF00AF,
    Color128:                  #AF00D7,
    Color129:                  #AF00FF,
    Color130:                  #AF5F00,
    Color131:                  #AF5F5F,
    Color132:                  #AF5F87,
    Color133:                  #AF5FAF,
    Color134:                  #AF5FD7,
    Color135:                  #AF5FFF,
    Color136:                  #AF8700,
    Color137:                  #AF875F,
    Color138:                  #AF8787,
    Color139:                  #AF87AF,
    Color140:                  #AF87D7,
    Color141:                  #AF87FF,
    Color142:                  #AFAF00,
    Color143:                  #AFAF5F,
    Color144:                  #AFAF87,
    Color145:                  #AFAFAF,
    Color146:                  #AFAFD7,
    Color147:                  #AFAFFF,
    Color148:                  #AFD700,
    Color149:                  #AFD75F,
    Color150:                  #AFD787,
    Color151:                  #AFD7AF,
    Color152:                  #AFD7D7,
    Color153:                  #AFD7FF,
    Color154:                  #AFFF00,
    Color155:                  #AFFF5F,
    Color156:                  #AFFF87,
    Color157:                  #AFFFAF,
    Color158:                  #AFFFD7,
    Color159:                  #AFFFFF,
    Color160:                  #D70000,
    Color161:                  #D7005F,
    Color162:                  #D70087,
    Color163:                  #D700AF,
    Color164:                  #D700D7,
    Color165:                  #D700FF,
    Color166:                  #D75F00,
    Color167:                  #D75F5F,
    Color168:                  #D75F87,
    Color169:                  #D75FAF,
    Color170:                  #D75FD7,
    Color171:                  #D75FFF,
    Color172:                  #D78700,
    Color173:                  #D7875F,
    Color174:                  #D78787,
    Color175:                  #D787AF,
    Color176:                  #D787D7,
    Color177:                  #D787FF,
    Color178:                  #D7AF00,
    Color179:                  #D7AF5F,
    Color180:                  #D7AF87,
    Color181:                  #D7AFAF,
    Color182:                  #D7AFD7,
    Color183:                  #D7AFFF,
    Color184:                  #D7D700,
    Color185:                  #D7D75F,
    Color186:                  #D7D787,
    Color187:                  #D7D7AF,
    Color188:                  #D7D7D7,
    Color189:                  #D7D7FF,
    Color190:                  #D7FF00,
    Color191:                  #D7FF5F,
    Color192:                  #D7FF87,
    Color193:                  #D7FFAF,
    Color194:                  #D7FFD7,
    Color195:                  #D7FFFF,
    Color196:                  #FF0000, // red
    Color197:                  #FF005F,
    Color198:                  #FF0087,
    Color199:                  #FF00AF,
    Color200:                  #FF00D7,
    Color201:                  #FF00FF, // fuchsia
    Color202:                  #FF5F00,
    Color203:                  #FF5F5F,
    Color204:                  #FF5F87,
    Color205:                  #FF5FAF,
    Color206:                  #FF5FD7,
    Color207:                  #FF5FFF,
    Color208:                  #FF8700,
    Color209:                  #FF875F,
    Color210:                  #FF8787,
    Color211:                  #FF87AF,
    Color212:                  #FF87D7,
    Color213:                  #FF87FF,
    Color214:                  #FFAF00,
    Color215:                  #FFAF5F,
    Color216:                  #FFAF87,
    Color217:                  #FFAFAF,
    Color218:                  #FFAFD7,
    Color219:                  #FFAFFF,
    Color220:                  #FFD700,
    Color221:                  #FFD75F,
    Color222:                  #FFD787,
    Color223:                  #FFD7AF,
    Color224:                  #FFD7D7,
    Color225:                  #FFD7FF,
    Color226:                  #FFFF00, // yellow
    Color227:                  #FFFF5F,
    Color228:                  #FFFF87,
    Color229:                  #FFFFAF,
    Color230:                  #FFFFD7,
    Color231:                  #FFFFFF, // white
    Color232:                  #080808,
    Color233:                  #121212,
    Color234:                  #1C1C1C,
    Color235:                  #262626,
    Color236:                  #303030,
    Color237:                  #3A3A3A,
    Color238:                  #444444,
    Color239:                  #4E4E4E,
    Color240:                  #585858,
    Color241:                  #626262,
    Color242:                  #6C6C6C,
    Color243:                  #767676,
    Color244:                  #808080, // grey
    Color245:                  #8A8A8A,
    Color246:                  #949494,
    Color247:                  #9E9E9E,
    Color248:                  #A8A8A8,
    Color249:                  #B2B2B2,
    Color250:                  #BCBCBC,
    Color251:                  #C6C6C6,
    Color252:                  #D0D0D0,
    Color253:                  #DADADA,
    Color254:                  #E4E4E4,
    Color255:                  #EEEEEE,
    ColorAliceBlue:            #F0F8FF,
    ColorAntiqueWhite:         #FAEBD7,
    ColorAquaMarine:           #7FFFD4,
    ColorAzure:                #F0FFFF,
    ColorBeige:                #F5F5DC,
    ColorBisque:               #FFE4C4,
    ColorBlanchedAlmond:       #FFEBCD,
    ColorBlueViolet:           #8A2BE2,
    ColorBrown:                #A52A2A,
    ColorBurlyWood:            #DEB887,
    ColorCadetBlue:            #5F9EA0,
    ColorChartreuse:           #7FFF00,
    ColorChocolate:            #D2691E,
    ColorCoral:                #FF7F50,
    ColorCornflowerBlue:       #6495ED,
    ColorCornsilk:             #FFF8DC,
    ColorCrimson:              #DC143C,
    ColorDarkBlue:             #00008B,
    ColorDarkCyan:             #008B8B,
    ColorDarkGoldenrod:        #B8860B,
    ColorDarkGray:             #A9A9A9,
    ColorDarkGreen:            #006400,
    ColorDarkKhaki:            #BDB76B,
    ColorDarkMagenta:          #8B008B,
    ColorDarkOliveGreen:       #556B2F,
    ColorDarkOrange:           #FF8C00,
    ColorDarkOrchid:           #9932CC,
    ColorDarkRed:              #8B0000,
    ColorDarkSalmon:           #E9967A,
    ColorDarkSeaGreen:         #8FBC8F,
    ColorDarkSlateBlue:        #483D8B,
    ColorDarkSlateGray:        #2F4F4F,
    ColorDarkTurquoise:        #00CED1,
    ColorDarkViolet:           #9400D3,
    ColorDeepPink:             #FF1493,
    ColorDeepSkyBlue:          #00BFFF,
    ColorDimGray:              #696969,
    ColorDodgerBlue:           #1E90FF,
    ColorFireBrick:            #B22222,
    ColorFloralWhite:          #FFFAF0,
    ColorForestGreen:          #228B22,
    ColorGainsboro:            #DCDCDC,
    ColorGhostWhite:           #F8F8FF,
    ColorGold:                 #FFD700,
    ColorGoldenrod:            #DAA520,
    ColorGreenYellow:          #ADFF2F,
    ColorHoneydew:             #F0FFF0,
    ColorHotPink:              #FF69B4,
    ColorIndianRed:            #CD5C5C,
    ColorIndigo:               #4B0082,
    ColorIvory:                #FFFFF0,
    ColorKhaki:                #F0E68C,
    ColorLavender:             #E6E6FA,
    ColorLavenderBlush:        #FFF0F5,
    ColorLawnGreen:            #7CFC00,
    ColorLemonChiffon:         #FFFACD,
    ColorLightBlue:            #ADD8E6,
    ColorLightCoral:           #F08080,
    ColorLightCyan:            #E0FFFF,
    ColorLightGoldenrodYellow: #FAFAD2,
    ColorLightGray:            #D3D3D3,
    ColorLightGreen:           #90EE90,
    ColorLightPink:            #FFB6C1,
    ColorLightSalmon:          #FFA07A,
    ColorLightSeaGreen:        #20B2AA,
    ColorLightSkyBlue:         #87CEFA,
    ColorLightSlateGray:       #778899,
    ColorLightSteelBlue:       #B0C4DE,
    ColorLightYellow:          #FFFFE0,
    ColorLimeGreen:            #32CD32,
    ColorLinen:                #FAF0E6,
    ColorMediumAquamarine:     #66CDAA,
    ColorMediumBlue:           #0000CD,
    ColorMediumOrchid:         #BA55D3,
    ColorMediumPurple:         #9370DB,
    ColorMediumSeaGreen:       #3CB371,
    ColorMediumSlateBlue:      #7B68EE,
    ColorMediumSpringGreen:    #00FA9A,
    ColorMediumTurquoise:      #48D1CC,
    ColorMediumVioletRed:      #C71585,
    ColorMidnightBlue:         #191970,
    ColorMintCream:            #F5FFFA,
    ColorMistyRose:            #FFE4E1,
    ColorMoccasin:             #FFE4B5,
    ColorNavajoWhite:          #FFDEAD,
    ColorOldLace:              #FDF5E6,
    ColorOliveDrab:            #6B8E23,
    ColorOrange:               #FFA500,
    ColorOrangeRed:            #FF4500,
    ColorOrchid:               #DA70D6,
    ColorPaleGoldenrod:        #EEE8AA,
    ColorPaleGreen:            #98FB98,
    ColorPaleTurquoise:        #AFEEEE,
    ColorPaleVioletRed:        #DB7093,
    ColorPapayaWhip:           #FFEFD5,
    ColorPeachPuff:            #FFDAB9,
    ColorPeru:                 #CD853F,
    ColorPink:                 #FFC0CB,
    ColorPlum:                 #DDA0DD,
    ColorPowderBlue:           #B0E0E6,
    ColorRebeccaPurple:        #663399,
    ColorRosyBrown:            #BC8F8F,
    ColorRoyalBlue:            #4169E1,
    ColorSaddleBrown:          #8B4513,
    ColorSalmon:               #FA8072,
    ColorSandyBrown:           #F4A460,
    ColorSeaGreen:             #2E8B57,
    ColorSeashell:             #FFF5EE,
    ColorSienna:               #A0522D,
    ColorSkyblue:              #87CEEB,
    ColorSlateBlue:            #6A5ACD,
    ColorSlateGray:            #708090,
    ColorSnow:                 #FFFAFA,
    ColorSpringGreen:          #00FF7F,
    ColorSteelBlue:            #4682B4,
    ColorTan:                  #D2B48C,
    ColorThistle:              #D8BFD8,
    ColorTomato:               #FF6347,
    ColorTurquoise:            #40E0D0,
    ColorViolet:               #EE82EE,
    ColorWheat:                #F5DEB3,
    ColorWhiteSmoke:           #F5F5F5,
    ColorYellowGreen:          #9ACD32,
