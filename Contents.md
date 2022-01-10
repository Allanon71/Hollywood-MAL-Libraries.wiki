### ANSI Lib
   ANSI lib is an include file for Hollywood that will help you to manage ANSI escape codes so you can print colored text in the console 
 of your host system.
   I’ve developed this library to have an invaluable help while I’m debugging applications because this way I’m able to spot on the fly 
 errors and/or warning messages that are hilighted from the rest of the messages.
   Of course you need that your host system console is able to understand ANSI ascape codes, but almost any OS is able to do that… except 
 Windows! For the Windows OS you need to install any thirdy party application to accomplish the task, on my development machine, running
 Windows 10, I’m using ansicon program to make use of ANSI codes.

IMPORTANT!
Don't forget to set this line in your source since most of the output is generated using the `DebugPrint()` command:

`@OPTIONS { ConsoleMode = True }`
 
#  ANSI Functions
   All ANSI related functions are mapped on the Ansi table. These functions are used to retrieve ANSI escape sequences to accomplish 
 various tasks like moving the cursor, clearing/deleting characters and o on.
 
#  TERM Functions
   All terminal related functions are mapped on the Term table. These functions are used to print string to the console or the get input 
 from the user.
 
#  MACROS and STYLES
   All recognized ANSI sequences are stored in the table Ansi.Code, this table is indexed with the sequence name, for each sequence a macro
 string has been defined to simplify the use of the escape codes, for example:

   `Ansi.Code.FgBlack` => Holds the escape sequence needed to set the foreground color to black, you can use this code in your strings like this:

   `Local myBlackText = Ansi.Code.FgBlack .. "Black world!"`

 But you can also use macro strings like this:

   `Local myBlackText = "~{FBLK}Black world!"`

## :: ANSI ::
* Ansi.GetClearCharacters()
* Ansi.GetCursorDown()
* Ansi.GetCursorLeft()
* Ansi.GetCursorMove()
* Ansi.GetCursorRight()
* Ansi.GetCursorUp()
* Ansi.GetDeleteCharacters()
* Ansi.GetDeleteLines()
* Ansi.GetInsertBlankLines()
* Ansi.GetRndBGColor()
* Ansi.GetRndFGColor()
* Ansi.Set()
 
## :: TERM OBJECT ::
* Term.App:ClearInfo()
* Term.App:ClearStatus()
* Term.App:ClearWarning()
* Term.App:GridView()
* Term.App:MenuAdd()
* Term.App:New()
* Term.App:Progress()
* Term.App:SetInfo()
* Term.App:SetStatus()
* Term.App:SetWarning()
* Term.App:ShowInput()
* Term.App:ShowMenu()
* Term.App:ShowMessage()
* Term.App:Start()
* Term.App:alignNumber()
 
## :: TERM FUNCTIONS ::
* Term.CTLine()
* Term.Clear()
* Term.GetSize()
* Term.Input()
* Term.Line()
* Term.Print()
* Term.PrintAt()
* Term.SetTermSize()
 
## :: TERM DRAWING ::
* Term.Draw.Box()
* Term.Draw.FBox()
* Term.Draw.HLine()
* Term.Draw.VLine()

