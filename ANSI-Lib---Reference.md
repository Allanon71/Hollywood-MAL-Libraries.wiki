# REFERENCE

## VARIABLES
All variables, tables and functions are mapped on the ANSI table, here is a list of variables used by the library:

```
Ansi = {} : Main library table
Ansi.Version = "1.4"        ; Library version
Ansi.Build   = "10/01/2022" ; Build/Release date
Ansi.Escape  = "\27"        ; Escape code
Ansi.Code    =              ; List of all escape codes
   ;-- table field ---|-- escape code ------------------|-- string shortcut / func name
   { Reset            = Ansi.Escape ..  "[0m",              ;~{RSET}
     BoldOn           = Ansi.Escape ..  "[1m",              ;~{BLD+}
     DimOn            = Ansi.Escape ..  "[2m",              ;~{DIM+}
     ItalicsOn        = Ansi.Escape ..  "[3m",              ;~{ITA+}
     UnderlineOn      = Ansi.Escape ..  "[4m",              ;~{UND+}
     BlinkOn          = Ansi.Escape ..  "[5m",              ;~{BLI+}
     InverseOn        = Ansi.Escape ..  "[7m",              ;~{INV+}
     HiddenOn         = Ansi.Escape ..  "[8m",              ;~{HID+}
     StrikethroughOn  = Ansi.Escape ..  "[9m",              ;~{STR+}
     BoldOff          = Ansi.Escape .. "[22m",              ;~{BLD-}
     ItalicsOff       = Ansi.Escape .. "[23m",              ;~{ITA-}
     UnderlineOff     = Ansi.Escape .. "[24m",              ;~{UND-}
     BlinkOff         = Ansi.Escape .. "[25m",              ;~{BLI-}
     InverseOff       = Ansi.Escape .. "[27m",              ;~{INV-}
     HiddenOff        = Ansi.Escape .. "[28m",              ;~{HID-}
     StrikethroughOff = Ansi.Escape .. "[29m",              ;~{STR-}
     FgBlack          = Ansi.Escape .. "[30m",              ;~{FBLK}
     FgRed            = Ansi.Escape .. "[31m",              ;~{FRED}
     FgGreen          = Ansi.Escape .. "[32m",              ;~{FGRN}
     FgYellow         = Ansi.Escape .. "[33m",              ;~{FYEL}
     FgBlue           = Ansi.Escape .. "[34m",              ;~{FBLU}
     FgMagenta        = Ansi.Escape .. "[35m",              ;~{FMAG}
     FgCyan           = Ansi.Escape .. "[36m",              ;~{FCYA}
     FgWhite          = Ansi.Escape .. "[37m",              ;~{FWHI}
     FgDefault        = Ansi.Escape .. "[39m",              ;~{FDEF}
     BgBlack          = Ansi.Escape .. "[40m",              ;~{BBLK}
     BgRed            = Ansi.Escape .. "[41m",              ;~{BRED}
     BgGreen          = Ansi.Escape .. "[42m",              ;~{BGRN}
     BgYellow         = Ansi.Escape .. "[43m",              ;~{BYEL}
     BgBlue           = Ansi.Escape .. "[44m",              ;~{BBLU}
     BgMagenta        = Ansi.Escape .. "[45m",              ;~{BMAG}
     BgCyan           = Ansi.Escape .. "[46m",              ;~{BCYA}
     BgWhite          = Ansi.Escape .. "[47m",              ;~{BWHI}
     BgDefault        = Ansi.Escape .. "[49m",              ;~{BDEF}
     MoveCursor       = Ansi.Escape .. "[{line};{column}H", ; GetCursorMove(l, c)
     MoveCursorUp     = Ansi.Escape .. "[{lines}A",         ; GetCursorUp(l)
     MoveCursorUp1    = Ansi.Escape .. "[1A",               ;~{M1UP}
     MoveCursorDown   = Ansi.Escape .. "[{lines}B",         ; GetCursorDown(l)
     MoveCursorDown1  = Ansi.Escape .. "[1B",               ;~{M1DO}
     MoveCursorRight  = Ansi.Escape .. "[{columns}C",       ; GetCursorRight(c)
     MoveCursorRight1 = Ansi.Escape .. "[1C",               ;~{M1RI}
     MoveCursorLeft   = Ansi.Escape .. "[{columns}D",       ; GetCursorLeft(c)
     MoveCursorLeft1  = Ansi.Escape .. "[1D",               ;~{M1LE}
     SaveCursor       = Ansi.Escape .. "[s",                ;~{SAVE}
     RestoreCursor    = Ansi.Escape .. "[u",                ;~{REST}
     Home             = Ansi.Escape .. "[H",                ;~{HOME}
     ClearBelow       = Ansi.Escape .. "[0J",               ;~{CLRB}
     ClearAbove       = Ansi.Escape .. "[1J",               ;~{CLRA}
     ClearHome        = Ansi.Escape .. "[2J",               ;~{CLRH}
     ClearLineRight   = Ansi.Escape .. "[K",                ;~{CLRR}
     ClearLineLeft    = Ansi.Escape .. "[1K",               ;~{CLRL}
     ClearLine        = Ansi.Escape .. "[2K",               ;~{CLIN}
     ClearCharacters  = Ansi.Escape .. "[{chars}X",         ; GetClearCharacters(c)
     Clear1Character  = Ansi.Escape .. "[1X",               ;~{C1CH}
     InsertBlankLines = Ansi.Escape .. "[{lines}L",         ; GetInsertBlankLines(l)
     Insert1BlankLine = Ansi.Escape .. "[1L",               ;~{I1BL}
     DeleteLines      = Ansi.Escape .. "[{lines}M",         ; GetDeleteLines(l)
     Delete1Line      = Ansi.Escape .. "[1M",               ;~{D1LI}
     DeleteCharacters = Ansi.Escape .. "[{chars}P",         ; GetDeleteCharacters(c)
     Delete1Character = Ansi.Escape .. "[1P",               ;~{D1CH}
     InsertCharacters = Ansi.Escape .. "[{chars}@",         ; GetInsertCharacters(c)
     Insert1Character = Ansi.Escape .. "[1@",               ;~{I1CH}
     ShowCursor       = Ansi.Escape .. "[?25h",             ;~{SHWC}
     HideCursor       = Ansi.Escape .. "[?25l",             ;~{HIDC}
     SetTerm          = Ansi.Escape .. "[={mode}h",         ; Set Terminal mode
     
     HLine            = Chr(8213),    ; Horizontal line character
     HHLine           = Chr(8215),    ; Double horizontal line character
     
     Gfx =                            ; Data related to the graphical functions
      { LLH           = Chr(9472),    ; ─	BOX DRAWINGS LIGHT HORIZONTAL  
        LLV           = Chr(9474),    ; │	BOX DRAWINGS LIGHT VERTICAL
        LLDR          = Chr(9484),    ; ┌	BOX DRAWINGS LIGHT DOWN AND RIGHT
        LLDL          = Chr(9488),    ; ┐	BOX DRAWINGS LIGHT DOWN AND LEFT
        LLUR          = Chr(9492),    ; └	BOX DRAWINGS LIGHT UP AND RIGHT
        LLUL          = Chr(9496),    ; ┘	BOX DRAWINGS LIGHT UP AND LEFT
        LLVL          = Chr(9508),    ; ┤       BOX DRAWINGS LIGHT VERTICAL LEFT
        LLVR          = Chr(9500),    ; ├       BOX DRAWINGS LGIHT VERTICAL RIGHT
        LLHU          = Chr(9524),    ; ┴       BOX DRAWINGS LIGHT HORIZONTAL UP
        LLHD          = Chr(9516),    ; ┬       BOX DRAWINGS LIGHT HORIZONTAL DOWN
        LLVH          = Chr(9532),    ; ┼       BOX DRAWINGS LIGHT VERTICAL HORIZONTAL
        
        ; Rounded Light Lines = RLL
        RLLDR         = Chr(9581),    ; ╭	BOX DRAWINGS LIGHT ARC DOWN RIGHT
        RLLDL         = Chr(9582),    ; ╮	BOX DRAWINGS LIGHT ARC DOWN LEFT
        RLLUL         = Chr(9583),    ; ╯	BOX DRAWINGS LIGHT ARC UP LEFT
        RLLUR         = Chr(9584),    ; ╰	BOX DRAWINGS LIGHT ARC UP RIGHT
        
        ; Blocks = B
        BUPH          = Chr(9600),   ; ▀	BOX DRAWINGS UPPER HALF
        BLO1E         = Chr(9601),   ; ▁	BOX DRAWINGS LOWER 1 EIGHTH
        BLO1Q         = Chr(9602),   ; ▂	BOX DRAWINGS LOWER 1 QUARTER
        BLO3E         = Chr(9603),   ; ▃	BOX DRAWINGS LOWER 3 EIGHTHS
        BLOH          = Chr(9604),   ; ▄	BOX DRAWINGS LOWER HALF
        BLO5E         = Chr(9605),   ; ▅	BOX DRAWINGS LOWER 5 EIGHTHS
        BLO3Q         = Chr(9606),   ; ▆	BOX DRAWINGS LOWER 3 QUARTERS
        BLO7E         = Chr(9607),   ; ▇	BOX DRAWINGS LOWER 7 EIGHTHS
        FB            = Chr(9608),   ; █	BOX DRAWINGS FULL BLOCK
        LSB           = Chr(9617),   ; ░        LIGHT SHADE
        MSB           = Chr(9618),   ; ▒        MEDIUM SHADE
        HSB           = Chr(9619),   ; ▓        HEAVY SHADE
        L7E           = Chr(9609),   ; ▉       BOX DRAWINGS LEFT 7 EIGHTHS
        L3Q           = Chr(9610),   ; ▊       BOX DRAWINGS LEFT 3 QUANRTERS
        L5E           = Chr(9611),   ; ▋       BOX DRAWINGS LEFT 5 EIGHTHS
        LH            = Chr(9612),   ; ▌	BOX DRAWINGS LEFT HALF
        L3E           = Chr(9613),   ; ▍       BOX DRAWINGS LEFT 3 EIGHTHS
        L1Q           = Chr(9614),   ; ▎       BOX DRAWINGS LEFT 1 QUARTER
        L1E           = Chr(9615),   ; ▏       BOX DRAWINGS LEFT 1 EIGHTH
        RH            = Chr(9616),   ; ▐        BOX DRAWINGS RIGHT HALF
        UP1E          = Chr(9620),   ; ▔       BOX DRAWINGS UPPER 1 EIGHTH
        R1E           = Chr(9621),   ; ▕       BOX DRAWINGS RIGHT 1 EIGHTH
        },

     ; These string are recognized to quickly setup a predefined style 
     ;--- NORMAL SET ---                                    ;~{NORM}
     ;--- NOTICE SET ---                                    ;~{NOTI}
     ;--- WARNING SET ---                                   ;~{WARN}
     ;--- ERROR SET ---                                     ;~{ERRO}
     ;--- ADVICE SET ---                                    ;~{ADVI}
     ;--- QUOTE SET ---                                     ;~{QUOT}
     ;--- PROMPT SET ---                                    ;~{PROM}
     }
```

***

## FOREGROUND COLORS
```
Ansi.FgColor =
  { Ansi.Code.FgBlack,
    Ansi.Code.FgRed,
    Ansi.Code.FgGreen,
    Ansi.Code.FgYellow,
    Ansi.Code.FgBlue,
    Ansi.Code.FgMagenta,
    Ansi.Code.FgCyan,
    Ansi.Code.FgWhite }
```

***

## BACKGROUND COLORS
```
Ansi.BgColor =
  { Ansi.Code.BgBlack,
    Ansi.Code.BgRed,
    Ansi.Code.BgGreen,
    Ansi.Code.BgYellow,
    Ansi.Code.BgBlue,
    Ansi.Code.BgMagenta,
    Ansi.Code.BgCyan,
    Ansi.Code.BgWhite }
```

***

## PREDEFINED STYLES
```
Term = {}
Term.AnsiMode     = False
Term.NormalColor  = { Bg = Ansi.Code.BgBlack, Fg = Ansi.Code.FgWhite,   Bold = False, Italic = False, Underline = False }
Term.NoticeColor  = { Bg = Ansi.Code.BgBlue, Fg = Ansi.Code.FgWhite,  Bold = True, Italic = False, Underline = False }
Term.WarningColor = { Bg = Ansi.Code.BgBlack, Fg = Ansi.Code.FgYellow,  Bold = True,  Italic = False, Underline = False }
Term.ErrorColor   = { Bg = Ansi.Code.BgRed,   Fg = Ansi.Code.FgYellow,  Bold = True,  Italic = False, Underline = False }
Term.AdviceColor  = { Bg = Ansi.Code.BgBlack, Fg = Ansi.Code.FgGreen,   Bold = True,  Italic = False, Underline = False }
Term.QuoteColor   = { Bg = Ansi.Code.BgBlack, Fg = Ansi.Code.FgRed,     Bold = True,  Italic = True,  Underline = False }
Term.PromptColor  = { Bg = Ansi.Code.BgRed, Fg = Ansi.Code.FgWhite, Bold = True,  Italic = True,  Underline = False }
Term.Size         = { Rows = 25, Columns = 80 }
```

***

## FUNCTIONS

### Term.SetTermSize(r, c, color)
Returns a string to set the terminal mode.

INPUT
* r : number of rows
* c : number of columns
* color : 1=Color mode, 0=Black&White mode

OUTPUT
* s : a string you have to print to the terminal to set it up

NOTES

Not all terminals supports this escape sequence.

***

### Term.GetSize()
**ACTUALLY NEED TESTING**
Retrieve the terminal size.

OUTPUT
* r : how many rows the terminal supports
* c : how many columns the terminal supports

NOTES

Not all terminals supports this command, if you execute this command from non-Linux systems the function will return the default sizes or the sizes you have set with `Term.SetTermSize(r, c, color)`

***

### Ansi.GetRndFgColor()
Returns a random foreground color

OUTPUT
* s : A string you can use to setup a random foreground color

***

### Ansi.GetRndBgColor()
Returns a random background color

OUTPUT
* s : A string you can use to setup a random background color

***

### Ansi.Set(value, termSize)
Switch ansi mode on or off and adjust the terminal size in characters.

INPUT
* value : True|False, True enables ansi mode, False disables it
* termSize : Optional table you can pass to set the default terminal size in characters.

EXAMPLE
The following command switch on the ansi mode and set the terminal size to the default size of 30 rows and 60 columns:
```
Ansi.Set(True, { 30, 60 })
```

***

### Ansi.GetDeleteLines(lines)
Return the escape sequence to delete <lines> rows.

INPUT
* lines : How many lines we have to delete

OUTPUT
* s : String with the requested ANSI escape sequence

***

### Ansi.GetInsertBlankLines(lines)
Return the escape sequence to insert <lines> blank rows.

INPUT
* lines : How many blank lines we have to insert

OUTPUT
* result : String with the requested ANSI escape sequence

***

### Ansi.GetClearCharacters(chars)
Returns a string with the ANSI escape sequence needed to clear 'chars' characters.

INPUT
* chars : How many charaters we have to clear

OUTPUT
* result : String with the requested ANSI escape sequence

***

### Ansi.GetInsertCharacters(chars)
Return the escape sequence to insert <chars> characters.

INPUT
* chars : How many charaters we have to insert

OUTPUT
* result : String with the requested ANSI escape sequence

***

### Ansi.GetDeleteCharacters(chars)
Return the escape sequence to delete <chars> characters.

INPUT
* chars : How many charaters we have to delete

OUTPUT
* result : String with the requested ANSI escape sequence

***

### Ansi.GetCursorMove(row, column)
Return the escape sequence to move the cursor to (row, column).

INPUT
* row : Row position
* column : Column position

OUTPUT
* result : String with the requested ANSI escape sequence

***

### Ansi.GetCursorUp(lines)
Return the escape sequence to move the cursor up <lines> lines.

INPUT
* lines : How many lines we want to move the cursor up

OUTPUT
* result : String with the requested ANSI escape sequence

***

### Ansi.GetCursorDown(lines)
Return the escape sequence to move the cursor down <lines> lines.

INPUT
* lines : How many lines we want to move the cursor down

OUTPUT
* result : String with the requested ANSI escape sequence

***

### Ansi.GetCursorRight(columns)
Return the escape sequence to move the cursor right <columns> chars.

INPUT
* columns : How many columns we want to move the cursor to the right

OUTPUT
* result : String with the requested ANSI escape sequence

***

### Ansi.GetCursorLeft(columns)
Return the escape sequence to move the cursor left 'columns' chars.

INPUT
* columns : How many columns we want to move the cursor to the left

OUTPUT
* result : String with the requested ANSI escape sequence

***

### Term.getInput(t, wordwrap, linefeed, maxLen)
Listen to stdin for a keypress

INPUT
* t : Message for the user
* wordwrap : TRUE to enable the wordwrap
* linefeed : TRUE to add a line feed at the end of he message
* maxLen : Max number of characters to read (default=1)

OUTPUT
* result : User's answer

NOTES

Right now the input need to be confirmed with the enter key.

***

### Term.Input(t, wordwrap, linefeed)
Prompt the user with a message.

INPUT
* t : Message for the user
* wordwrap : TRUE to enable the wordwrap
* linefeed : TRUE to add a line feed at the end of the message

OUTPUT
* result : User's answer

***

### Term.PrintAt(r, c, txt)
Print a string to the terminal.

INPUT
* t : Message to print
* wordwrap : TRUE to enable wordwrap (default=True)
* newlineoffset : Offset to the right when a newline occurs (default=0)
* linefeed : TRUE to add a final linefeed (default=True)
* _INTERNAL getdata : Used by the input routine_

NOTES

This function supports all the string shortcuts like ~{BLD+}, ~{BLD-}, etc..

***

### Term.Draw.FBox(options)
Draw a filled box

INPUT
* options : a table with the following fields
  * row : starting row position
  * column : starting column position
  * width : box width in characters
  * height : box height in characters
  * color : box color (optional)

***

### Term.Draw.Box(options)
Draw an empty box

INPUT
* options : a table with the following fields
  * row : starting row position
  * column : starting column position
  * width : box width in characters
  * height : box height in characters
  * color : box color (optional)
  * type : line type, only 'light' (default) is supported
  * angles : angles type, 'squared' (default) or 'rounded'

***

### Term.Draw.HLine(options)
Draw an horizontal line

INPUT
* options : a table with the following fields
  * row : starting vertical position
  * column : starting horizontal position
  * length : line lenght in characters
  * color : line color
  * type : line type, can be 'light' or 'full'

***

### Term.Draw.VLine(options)
Draw an verticalline

INPUT
* options : a table with the following fields
  * row : starting vertical position
  * column : starting horizontal position
  * length : line lenght in characters
  * color : line color
  * type : line type, can be 'light' or 'full'

***

### Term.Line(character, style)
Draw a line with the <character> line and the given 'style'.

INPUT
* character: Character used to draw the line
* style : Character style, supports also string shortcuts, default is '~{NORM}'

***

### Term.CTLine(character, txt, style)
Draw a line with the given 'character' and center on it the given 'txt' text with the specified 'style'.

INPUT
* character : Character used to draw the line
* txt : Text to center
* style : Character style, supports also string shortcuts, default is '~{NORM}'

***

### Term.Clear()
Clear the terminal window

***

## TERM APP CLASS
This class offers several method to let you quickly build terminal applications, if you look at the class definition, which is stored in the `Term.App` table, you can edit the default values of the offered unftionalities editing them.
Here is a brief description of what's stored inside this class:

```
  { Name = "",            ; Application Name
    Version = "",         ; App version
    Build = "",           ; App Build
    Copyright = "",       ; Copyright Owner
    
    TermSize = { 25, 40 },; Terminal size (rows, columns)
    
    Menu = { },           ; Table of all available menus
    MenuHistory = { },    ; Table to track the menu levels
    
    Layout =              ; Table to define the application layout
      { Header = 
        { Value = "{AppName} v{AppVersion} ({AppBuild}) - {Copyright}",
          Color = Ansi.Code.BoldOn .. Ansi.Code.FgYellow .. Ansi.Code.BgBlue,
          Row = 1
          },
        Info =    ; Used only by the GridView
        { Value = "",
          Color = Ansi.Code.BoldOn .. Ansi.Code.FgWhite .. Ansi.Code.BgGreen,
          Row = -1
          },
        Status =
        { Value = "",
          Color = Ansi.Code.BoldOn .. Ansi.Code.FgCyan .. Ansi.Code.BgBlue,
          Row   = -1
          },
        Warning =
        { Value = "",
          Color = Ansi.Code.BoldOn .. Ansi.Code.FgYellow .. Ansi.Code.BgRed,
          Row = -1 },
        MenuState =       ; Row to show the menu navigation
        { Value = "",
          Color = Ansi.Code.BoldOn .. Ansi.Code.FgWhite .. Ansi.Code.BgCyan,
          Row = 2,
          ArrowChar = Chr(187), ;" > ",
          ArrowColor = Ansi.Code.FgYellow .. Ansi.Code.BgBlack
          },
        Prompt =          ; Prompt menu definition
        { Row = 22,
          Column = 1,
          Prefix = " ",
          Postfix = ": ",
          Color = Ansi.Code.BoldOff .. Ansi.Code.FgBlack .. Ansi.Code.BgWhite,
          Value = "Command",
          UserInputColor = Ansi.Code.BoldOn .. Ansi.Code.FgYellow .. Ansi.Code.BgBlack
          },
        Message =
        { firstRow = 3,
          vLenght = 18,
          Color = Ansi.Code.BoldOff .. Ansi.Code.FgWhite .. Ansi.Code.BgBlue,
          BgColor = Ansi.Code.BoldOff .. Ansi.Code.FgBlue .. Ansi.Code.BgBlue,
          TextColor = Ansi.Code.BoldOn .. Ansi.Code.FgWhite .. Ansi.Code.BgBlue
          },
        MenuItems =       ; Defines how to render menu items
        { firstRow = 4,
          vLength  = 15,
          Command =
          { Length = 5,
            Color = Ansi.Code.BoldOn .. Ansi.Code.FgWhite .. Ansi.Code.BgBlue,
            Column1 = 2,
            Column2 = 41 
            },
          Desc =
          { Length = 30,
            Color = Ansi.Code.BoldOn .. Ansi.Code.FgWhite .. Ansi.Code.BgBlack,
            Column1 = 8,
            Column2 = 47,
            tag1 =
              { symbol = ":G:", code = Ansi.Code.FgGreen }
            },
          Header =
          { Color = Ansi.Code.BoldOn .. Ansi.Code.FgYellow .. Ansi.Code.BgMagenta
            },
          Empty =
          { DrawLine = True,
            Color = Ansi.Code.BoldOff .. Ansi.Code.FgWhite .. Ansi.Code.BgBlack
            },
          VLines =
          { DrawLine = True,
            Color = Ansi.Code.BoldOff .. Ansi.Code.FgWhite .. Ansi.Code.BgBlack
            }
          },
        TextMsg =
          { Hilight = Ansi.Code.BoldOn .. Ansi.Code.FgYellow .. Ansi.Code.BgBlue,
            Normal  = Ansi.Code.BoldOn .. Ansi.Code.FgWhite .. Ansi.Code.BgBlue
            },
        GridView =
          { Color =
            { HeaderBg   = Ansi.Code.BgGreen,
              HeaderFg   = Ansi.Code.BoldOn .. Ansi.Code.FgYellow,
              HeaderLine = Ansi.Code.BoldOn .. Ansi.Code.FgCyan .. Ansi.Code.BgBlack,
              DataArea   = Ansi.Code.FgBlack,
              Hilighted  = Ansi.Code.BoldOn .. Ansi.Code.FgYellow .. Ansi.Code.BgBlue,
              Normal     = Ansi.Code.BoldOff .. Ansi.Code.FgWhite .. Ansi.Code.BgBlack,
              PromptPre  = Ansi.Code.BoldOn .. Ansi.Code.FgYellow .. Ansi.Code.BgMagenta,
              PromptPost = Ansi.Code.BoldOn .. Ansi.Code.FgGreen .. Ansi.Code.BgBlack,
              },
            VLines = True,
            Row = 22,
            }
        }
  
    }
```

***

### Term.App:New()
Returns a new `Term.App` object you can use as a basis for your applications.

OUTPUT
* termAppObj : A new Term App Object

***

### Term.App:_DrawMenuState(txt)
INTERNAL : Used to draw the menu navigation bar

***

### Term.App:_DrawStatus(txt)
INTERNAL : Used to draw the 'txt' text into the status line
Use the :SetStatus() method

***

### Term.App:_Drawinfo(txt)
INTERNAL : Used to draw the 'txt' text into the infoline
Use the :SetInfo() method

***

### Term.App:_DrawWarning(txt)
INTERNAL : Used to draw the 'txt' text into the warning line
Use the :SetWarning() method

***

### Term.App:_FullWidth(txt, align)
Add spaces to the given 'txt' to obtain a full width string.

INPUT
* txt : source text
* align : text alignment, 1=left, -1=right

***

### Term.App:_FixedWidth(txt, size, align)
Returns a string with the length equal to 'size' adding spaces to the 'txt' text.
If the text is longer that the specified size the a sign '»' or '«' or both will be added to indicate that the string to display is incomplete.

INPUT
* txt : text to process
* size : desired size in characters
* align : 1=left, 0=center, -1=right

***

### Term.App:_DrawHeader()
Used internally to draw the application's header

***

### Term.App:_DrawMenuItems(menuEntry)
INTERNAL method used to draw menu entries

***

### Term.App:SetStatus(txt)
Sets the status line with the given 'txt' text

INPUT
* txt : text to print in the status line

***

### Term.App:ClearStatus()
Used to clear the status line

***

### Term.App:SetInfo(txt) 
Sets the info line with the given 'txt' text

INPUT
* txt : text to print in the info line

***

### Term.App:ClearInfo()
Used to clear the info line

***

### Term.App:SetWarning(txt) 
Sets the warning line with the given 'txt' text

INPUT
* txt : text to print in the warning line

***

### Term.App:ClearWarning()
Used to clear the warning line

***

### Term.App:MenuAdd(name, items)
With this method you can define the application menus.

INPUT
* name : the menu name
* items : a table composed by menu entries, each entry must have the following structure
  * command : the command string the user has to type to select that entry
  * description : the menu entry's description
  * callback : a callback function or a string with a submenu namepreviously defined using :MenuAdd() method

NOTES

If command is an empty string it will be interpreted as an header/separator

***

### Term.App:alignNumber(value, decimals, size)
Returns a string with the specified 'value' number aligned and with the specified decimal places.

INPUT
* value : number to process
* decimals : how many decimal places are needed
* size : length of the desired string in characters

***

### Term.App:ShowMessage(txt, waitkey, wordwrap)
Show a message.

INPUT
* txt : message text
* waitkey : True (default) to wait for neter key to be pressed, this will automatically print the string 'HIT ENTER TO CONTINUE' at the bottom of the 
message box.
* wordwrap : True (default) to worwrap the message text.

***

### Term.App:GridView(data, columns, headers, positions, callback, info, formats)
Show the given data in a grid view, also allow the user to select items and perform actions attached to the 'callback' function.

INPUT
* data : A table of all columns, each column with its data records
* columns : Column names (use the sign '>' to left align the column contents)
* headers : Column headers
* positions : Column positions, you can specify the last position which determines the end position of the last column
* callback : Callback function to call when a row is selected
* info : Custom info text to put into the info line
* formats : Optional table to represent columns (default format is '%s')

NOTES

Default key to interact with this control are:
* Move down 1 row : s
* Move down one page : S
* Move up one row : w
* Move up one page : W
* Move left one column : d
* Move left one page : D
* Move right one column : d
* Move right one page : D
* Select item : SPACE
* Find data : f
* Find next : F
* Exit from the grid view : Q

IMPORTANT:
Due to a limitation of Hollywood the keypresses must be confirmed with the ENTER key.

***

### Term.App:ShowInput(txt, req)
Request the user to type some input.

INPUT
* txt : Message to show in the text box
* req : Message to show in the input line

OUTPUT
* answer : the text typed by the user

***

### Term.App:ShowMenu(menuEntry)
Show the specified menu entry, in a normal situation you have to display the first menu you have defined and the linked submenu will be displayed automatically when the user select them.

INPUT
* menuEntry : name of the menu to show

***

### Term.App:Progress(txt, vcurr, vmax)
Simple progress display used to monitor long activities and give the user a visual feedback.

INPUT
* txt : The message to show
* vcurr : current value of the operation
* vmax : maximum value

NOTES

The progree display will be showed in the status line.

***

### Term.App:Start(menuEntry)
When you have defined all your menu entries you need to call this method to start the system and the automatic menu management.

INPUT
* menuEntry : the name of the first menu you want to display

***

### Term.TEST()
This function is used to test the library and to include some examples.

***
