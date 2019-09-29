# Options

Mi-ide stores all of the user configuration in its configuration directory.

Mi-ide uses the `$XDG_CONFIG_HOME/mi-ide` as the configuration directory. As per
the XDG spec, if `$XDG_CONFIG_HOME` is not set, `~/.config/mi-ide` is used as
the config directory.

Remember that all this configurations can be modified in the Menu > Global Settings

![settings](images/2019/09/settings.png)

This is the list of names in case you need a more detailed reference of there use.

Here are the options that you can set:

* `autoclose`: when `true`, if you type any of the following characters `{[('"` the editor will immediatly will add the caracter that will close `}])'"` and let your write in between them.

* `autoindent`: when creating a new line use the same indentation as the previous line.

	default value: `true`

* `autoreload`: when `true`, will reload the editor without asking.


* `autosave`: mi-ide will save the buffer every 8 seconds automatically. mi-ide
   also will automatically save and quit when you exit without asking. Be
   careful when using this feature, because you might accidentally save a file,
   overwriting what was there before.

	default value: `false`

* `basename`: in the infobar, show only the basename of the file being edited
   rather than the full path.

    default value: `false`

* `colorcolumn`: if this is not set to 0, it will display a column at the
  specified column. This is useful if you want column 80 to be highlighted
  special for example.

	default value: `0`

* `colorscheme`: loads the colorscheme stored in
   $(configDir)/colorschemes/`option`.mi-ide, This setting is `global only`.

	default value: `default`

* `cursorcolor`: `empty | disabled | a color` Empty and disabled have the same meaning. It means that the cursor should have the original white color. Color can be any valid RGC color (#ff0000) or a valid color name (look at the list at the bottom of this page). The color has to be different than red because the color red is hard coded into the editor to represent when the editor is in "Overwrte mode"

* `cursorline`: highlight the line that the cursor is on in a different color
   (the color is defined by the colorscheme you are using).

	default value: `true`

* `cursorshape`: `empty,disabled,block,ibaem,underline`. Empty an disabled have the same meaning. This option is not compatible with all terminals, you need to test if it works for your terminal or not.
    - `disabled`: You tell the editor that your terminal does not support the ability to set a cursor shape using commands from the terminal.
    - `block`: You are telling the editor that the terminal supports change cursor type. In this case, when you enter into Overwrte mode, the cursor will change to color red and underline.
    - `ibeam`: The cursor will be a vertical line. And in overwrite mode the cursor will change to a red underline.
    - `underline`: The cursor shows as an underline, and in overwrite mode as a red block.


* `eofnewline`: mi-ide will automatically add a newline to end of the file when saving.

	default value: `false`

* `fastdirty`: this determines what kind of algorithm mi-ide uses to determine if
   a buffer is modified or not. When `fastdirty` is on, mi-ide just uses a
   boolean `modified` that is set to `true` as soon as the user makes an edit.
   This is fast, but can be inaccurate. If `fastdirty` is off, then mi-ide will
   hash the current buffer against a hash of the original file (created when the
   buffer was loaded). This is more accurate but obviously more resource
   intensive. This option is only for people who really care about having
   accurate modified status.

	default value: `true`

* `fileformat`: this determines what kind of line endings mi-ide will use for the
   file. UNIX line endings are just `\n` (lf) whereas dos line endings are
   `\r\n` (crlf). The two possible values for this option are `unix` and `dos`.
   The fileformat will be automatically detected and displayed on the statusline
   but this option is useful if you would like to change the line endings or if
   you are starting a new file.

	default value: `unix`

* `indentchar`: sets the indentation character.

	default value: ` `

* `keepautoindent`: when using autoindent, whitespace is added for you. This
   option determines if when you move to the next line without any insertions
   the whitespace that was added should be deleted. By default the autoindent
   whitespace is deleted if the line was left empty.

	default value: `false`

* `lang`: It lets you choose from the installed translations, which you want to use.

    default value: `en_US`

* `pluginchannels`: contains all the channels mi-ide's plugin manager will search
   for plugins in. A channel is simply a list of 'repository' json files which
   contain metadata about the given plugin. See the `Plugin Manager` section of
   the `plugins` help topic for more information.

   default value: `https://raw.githubusercontent.com/hanspr/mi-channel/master/plugins.json`

* `pluginrepos`: contains all the 'repositories' mi-ide's plugin manager will
   search for plugins in. A repository consists of a `repo.json` file which
   contains metadata for a single plugin.

	default value: ` `

* `matchbrace`: `true`, the editor will highlight the closing character, using the color defined in the selected colorscheme


* `mouse`: `true` if mouse support is enabled.

    - `matchtraceleft`: If the bracematch should happen when the cursor is on top of the character or when is located at the right of it (the character is a its left).

    default : `false`

* `rmtrailingws`: mi-ide will automatically trim trailing whitespaces at eol on save or when you type the "End" key.

	default value: `false`

* `ruler`: display line numbers.

	default value: `true`

* `savecursor`: remember where the cursor was last time the file was opened and
   put it there when you open the file again.

	default value: `false`

* `savehistory`: remember command history between closing and re-opening
   mi-ide.

    default value: `true`

* `saveundo`: when this option is on, undo is saved even after you close a file
   so if you close and reopen a file, you can keep undoing.

	default value: `false`

* `scrollmargin`: amount of lines you would like to see above and below the
   cursor.

	default value: `3`

* `smartindent`: It works only on languages that use braces to define blocks; "C" like languages
   When you type the Tab key mi-ide will attempt to indent the line to the correct depth of
   indentation. The functionality should be activated by languages that use braces for blocks of code. Like : C, C++, Java, PHP, Python, Perl, go, etc.

   default value: `false`

* `smartpaste`: should mi-ide add leading whitespace when pasting multiple lines?
   This will attempt to preserve the current indentation level when pasting an
   unindented block.

	default value: `true`

* `softwrap`: should mi-ide wrap lines that are too long to fit on the screen.

	default value: `false`

* `splitbottom`: when a horizontal split is created, should it be created below
   the current split?

	default value: `true`

* `splitempty`: `false`. If set to true, every time you make a split the buffer will be empty. If set to true, the new buffer will open with the current, file that is in the view.

    default value: `false`

* `splitright`: when a vertical split is created, should it be created to the
   right of the current split?

	default value: `true`

* `syntax`: turns syntax on or off.

	default value: `true`

* `tabindents`: if the tab should insert a real tab

	default value: `false`

* `tabmovement`: navigate spaces at the beginning of lines as if they are tabs
   (e.g. move over 4 spaces at once). This option only does anything if
   `tabstospaces` is on.

	default value: `false`

* `tabsize`: sets the tab size to `option`

	default value: `4`

* `tabstospaces`: use spaces instead of tabs

	default value: `false`

* `termtitle`: defines whether or not your terminal's title will be set by mi-ide
   when opened.

	default value: `false`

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
