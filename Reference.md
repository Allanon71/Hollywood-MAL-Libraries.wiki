### REFERENCE

## VARIABLES
All variables, tables and functions are mapped on the ANSI table, here is a list of variables used by the library:

`Ansi = {}` : Main library table

`Ansi.Version = "1.4"` : Library version

`Ansi.Build   = "10/01/2022"` : Build/Release date

`Ansi.Escape  = "\27"` : Escape code

`Ansi.Code    =` : List of all escape codes

   `{ Reset            = Ansi.Escape ..  "[0m",              ;~{RSET}`
     `BoldOn           = Ansi.Escape ..  "[1m",              ;~{BLD+}`
     `DimOn            = Ansi.Escape ..  "[2m",              ;~{DIM+}`
     `ItalicsOn        = Ansi.Escape ..  "[3m",              ;~{ITA+}`
     `UnderlineOn      = Ansi.Escape ..  "[4m",              ;~{UND+}`
     `BlinkOn          = Ansi.Escape ..  "[5m",              ;~{BLI+}`
     `InverseOn        = Ansi.Escape ..  "[7m",              ;~{INV+}`
     `HiddenOn         = Ansi.Escape ..  "[8m",              ;~{HID+}`
     `StrikethroughOn  = Ansi.Escape ..  "[9m",              ;~{STR+}`
     `BoldOff          = Ansi.Escape .. "[22m",              ;~{BLD-}`
     `ItalicsOff       = Ansi.Escape .. "[23m",              ;~{ITA-}`
     `UnderlineOff     = Ansi.Escape .. "[24m",              ;~{UND-}`
     `BlinkOff         = Ansi.Escape .. "[25m",              ;~{BLI-}`
     `InverseOff       = Ansi.Escape .. "[27m",              ;~{INV-}`
     `HiddenOff        = Ansi.Escape .. "[28m",              ;~{HID-}`
     `StrikethroughOff = Ansi.Escape .. "[29m",              ;~{STR-}`
     `FgBlack          = Ansi.Escape .. "[30m",              ;~{FBLK}`
     `FgRed            = Ansi.Escape .. "[31m",              ;~{FRED}`
     `FgGreen          = Ansi.Escape .. "[32m",              ;~{FGRN}`
     `FgYellow         = Ansi.Escape .. "[33m",              ;~{FYEL}`
     `FgBlue           = Ansi.Escape .. "[34m",              ;~{FBLU}`
     `FgMagenta        = Ansi.Escape .. "[35m",              ;~{FMAG}`
     `FgCyan           = Ansi.Escape .. "[36m",              ;~{FCYA}`
     `FgWhite          = Ansi.Escape .. "[37m",              ;~{FWHI}`
     `FgDefault        = Ansi.Escape .. "[39m",              ;~{FDEF}`
     `BgBlack          = Ansi.Escape .. "[40m",              ;~{BBLK}`
     `BgRed            = Ansi.Escape .. "[41m",              ;~{BRED}`
     `BgGreen          = Ansi.Escape .. "[42m",              ;~{BGRN}`
     `BgYellow         = Ansi.Escape .. "[43m",              ;~{BYEL}`
     `BgBlue           = Ansi.Escape .. "[44m",              ;~{BBLU}`
     `BgMagenta        = Ansi.Escape .. "[45m",              ;~{BMAG}`
     `BgCyan           = Ansi.Escape .. "[46m",              ;~{BCYA}`
     `BgWhite          = Ansi.Escape .. "[47m",              ;~{BWHI}`
     `BgDefault        = Ansi.Escape .. "[49m",              ;~{BDEF}`
     `MoveCursor       = Ansi.Escape .. "[{line};{column}H", ; GetCursorMove(l, c)`
     `MoveCursorUp     = Ansi.Escape .. "[{lines}A",         ; GetCursorUp(l)`
     `MoveCursorUp1    = Ansi.Escape .. "[1A",               ;~{M1UP}`
     `MoveCursorDown   = Ansi.Escape .. "[{lines}B",         ; GetCursorDown(l)`
     `MoveCursorDown1  = Ansi.Escape .. "[1B",               ;~{M1DO}`
     `MoveCursorRight  = Ansi.Escape .. "[{columns}C",       ; GetCursorRight(c)`
     `MoveCursorRight1 = Ansi.Escape .. "[1C",               ;~{M1RI}`
     `MoveCursorLeft   = Ansi.Escape .. "[{columns}D",       ; GetCursorLeft(c)`
     `MoveCursorLeft1  = Ansi.Escape .. "[1D",               ;~{M1LE}`
     `SaveCursor       = Ansi.Escape .. "[s",                ;~{SAVE}`
     `RestoreCursor    = Ansi.Escape .. "[u",                ;~{REST}`
     `Home             = Ansi.Escape .. "[H",                ;~{HOME}`
     `ClearBelow       = Ansi.Escape .. "[0J",               ;~{CLRB}`
     `ClearAbove       = Ansi.Escape .. "[1J",               ;~{CLRA}`
     `ClearHome        = Ansi.Escape .. "[2J",               ;~{CLRH}`
     `ClearLineRight   = Ansi.Escape .. "[K",                ;~{CLRR}`
     `ClearLineLeft    = Ansi.Escape .. "[1K",               ;~{CLRL}`
     `ClearLine        = Ansi.Escape .. "[2K",               ;~{CLIN}`
     `ClearCharacters  = Ansi.Escape .. "[{chars}X",         ; GetClearCharacters(c)`
     `Clear1Character  = Ansi.Escape .. "[1X",               ;~{C1CH}`
     `InsertBlankLines = Ansi.Escape .. "[{lines}L",         ; GetInsertBlankLines(l)`
     `Insert1BlankLine = Ansi.Escape .. "[1L",               ;~{I1BL}`
     `DeleteLines      = Ansi.Escape .. "[{lines}M",         ; GetDeleteLines(l)`
     `Delete1Line      = Ansi.Escape .. "[1M",               ;~{D1LI}`
     `DeleteCharacters = Ansi.Escape .. "[{chars}P",         ; GetDeleteCharacters(c)`
     `Delete1Character = Ansi.Escape .. "[1P",               ;~{D1CH}`
     `InsertCharacters = Ansi.Escape .. "[{chars}@",         ; GetInsertCharacters(c)`
     `Insert1Character = Ansi.Escape .. "[1@",               ;~{I1CH}`
     `ShowCursor       = Ansi.Escape .. "[?25h",             ;~{SHWC}`
     `HideCursor       = Ansi.Escape .. "[?25l",             ;~{HIDC}`
     
     `SetTerm          = Ansi.Escape .. "[={mode}h",`
     
     `HLine            = Chr(8213),`
     `HHLine           = Chr(8215),`
     
     `Gfx =`
      `{ ; Light Lines = LL`
        `; H = Horizontal, V = Vertical`
        `; L = Left, R = Right`
        `; U = Up, D = Down`
        `LLH           = Chr(9472),  ; ─	BOX DRAWINGS LIGHT HORIZONTAL  `
        `LLV           = Chr(9474),  ; │	BOX DRAWINGS LIGHT VERTICAL`
        `LLDR          = Chr(9484),  ; ┌	BOX DRAWINGS LIGHT DOWN AND RIGHT`
        `LLDL          = Chr(9488),  ; ┐	BOX DRAWINGS LIGHT DOWN AND LEFT`
        `LLUR          = Chr(9492),  ; └	BOX DRAWINGS LIGHT UP AND RIGHT`
        `LLUL          = Chr(9496),  ; ┘	BOX DRAWINGS LIGHT UP AND LEFT`
        `LLVL          = Chr(9508),  ; ┤ BOX DRAWINGS LIGHT VERTICAL LEFT`
        `LLVR          = Chr(9500),  ; ├ BOX DRAWINGS LGIHT VERTICAL RIGHT`
        `LLHU          = Chr(9524),  ; ┴ BOX DRAWINGS LIGHT HORIZONTAL UP`
        `LLHD          = Chr(9516),  ; ┬ BOX DRAWINGS LIGHT HORIZONTAL DOWN`
        `LLVH          = Chr(9532),  ; ┼ BOX DRAWINGS LIGHT VERTICAL HORIZONTAL`
        
        `; Rounded Light Lines = RLL`
        `RLLDR         = Chr(9581),  ; ╭	BOX DRAWINGS LIGHT ARC DOWN RIGHT`
        `RLLDL         = Chr(9582),  ; ╮	BOX DRAWINGS LIGHT ARC DOWN LEFT`
        `RLLUL         = Chr(9583),  ; ╯	BOX DRAWINGS LIGHT ARC UP LEFT`
        `RLLUR         = Chr(9584),  ; ╰	BOX DRAWINGS LIGHT ARC UP RIGHT`
        
        `; Block = B`
        `; UP = Upper, LO = Lower`
        `; H = Half, Q = Quarter, E = Eighth, F = Full`
        `; R = Right, L = Left`
        `BUPH          = Chr(9600),  ; ▀	BOX DRAWINGS UPPER HALF`
        `BLO1E         = Chr(9601),  ; ▁	BOX DRAWINGS LOWER 1 EIGHTH`
        `BLO1Q         = Chr(9602),  ; ▂	BOX DRAWINGS LOWER 1 QUARTER`
        `BLO3E         = Chr(9603),  ; ▃	BOX DRAWINGS LOWER 3 EIGHTHS`
        `BLOH          = Chr(9604),  ; ▄	BOX DRAWINGS LOWER HALF`
        `BLO5E         = Chr(9605),  ; ▅	BOX DRAWINGS LOWER 5 EIGHTHS`
        `BLO3Q         = Chr(9606),  ; ▆	BOX DRAWINGS LOWER 3 QUARTERS`
        `BLO7E         = Chr(9607),  ; ▇	BOX DRAWINGS LOWER 7 EIGHTHS`
        `FB            = Chr(9608),  ; █	BOX DRAWINGS FULL BLOCK`
        `LSB           = Chr(9617),  ; ░ LIGHT SHADE`
        `MSB           = Chr(9618),  ; ▒ MEDIUM SHADE`
        `HSB           = Chr(9619),  ; ▓ HEAVY SHADE`
        `L7E           = Chr(9609),  ; ▉ BOX DRAWINGS LEFT 7 EIGHTHS`
        `L3Q           = Chr(9610),  ; ▊ BOX DRAWINGS LEFT 3 QUANRTERS`
        `L5E           = Chr(9611),  ; ▋ BOX DRAWINGS LEFT 5 EIGHTHS`
        `LH            = Chr(9612),  ; ▌	BOX DRAWINGS LEFT HALF`
        `L3E           = Chr(9613),  ; ▍ BOX DRAWINGS LEFT 3 EIGHTHS`
        `L1Q           = Chr(9614),  ; ▎ BOX DRAWINGS LEFT 1 QUARTER`
        `L1E           = Chr(9615),  ; ▏ BOX DRAWINGS LEFT 1 EIGHTH`
        `RH            = Chr(9616),  ; ▐ BOX DRAWINGS RIGHT HALF`
        `UP1E          = Chr(9620),  ; ▔ BOX DRAWINGS UPPER 1 EIGHTH`
        `R1E           = Chr(9621),  ; ▕ BOX DRAWINGS RIGHT 1 EIGHTH`
        `},`


     

     `;--- NORMAL SET ---                                    ;~{NORM}`
     `;--- NOTICE SET ---                                    ;~{NOTI}`
     `;--- WARNING SET ---                                   ;~{WARN}`
     `;--- ERROR SET ---                                     ;~{ERRO}`
     `;--- ADVICE SET ---                                    ;~{ADVI}`
     `;--- QUOTE SET ---                                     ;~{QUOT}`
     `;--- PROMPT SET ---                                    ;~{PROM}`
     `}`

`
