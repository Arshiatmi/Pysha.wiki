Welcome to the Pysha wiki(Functions)!

## pp(*args,curly_c=Fore.RESET,colon_c=Fore.RESET,quote_c=Fore.RESET,mode='k',end='\n')

Abbreviation of Pretty Print.

Args:

    You Can Give As Much As You Can For Print :)

Kwargs:

    curly_c : Set Curly Brackets Colors or "{}" Color.

    colon_c : Set Colon Colors or ":" Color.

    quote_c : Set Quote Colors or "'" Color.

    mode    : Set Mode Of pp. Modes Are 'k' And 'i'. You Can Read About
                Them In Modes Part.

    end     : This Will Set End Of Print. Default Is '\n'.


Modes : 

    k : This Will Use all colors That You Specified As Kwargs.

    i : This Will Ignore Colors(curly_c,colon_c,quote_c) That You
            Specified In Kwargs. 

## Decorator : timer(string)

This Function Acts As A Decorator For Check Spent Time On Executing Functions.

Args:

    Gets One Argument For Printing Format. For Example :

        @time("Spent Time Was _T_")
        def test():
            return True

    And Output Of This Code After Calling test() Will Be Something Like That : 
        Spent Time Was 0:00:00.100404

Important Parameters : 

    _T_ : Will Be Replaced With [Hour]:[Minute]:[Second].[MiliSecond]

    _H_ : Will Be Replaced With [Hour]

    _M_ : Will Be Replaced With [Minute]

    _S_ : Will Be Replaced With [Second]

    _MS_ : Will Be Replaced With [MiliSecond]

## rect(*args, text_color=Fore.RESET, first_line=("=",Fore.RESET), sep=("|",Fore.RESET), last_line=("=",Fore.RESET), distance_up=1, distance_down=1, length=30, p=True)

This Function Will Draw A Rectangle Plus Your Target Text Middle Of It.

Args:

    Just Your Texts. You Can Pass It Like rect("hello","Thanks") Or rect("hello\nThanks")
kwargs:

    text_color    ->   Color Of Your Text.

    first_line    ->   This Parameter Will Set First Line Character And Color.
                        You Can Pass A Character, Default Text Color Will Be Setted.
                        Or You Can Pass A Tuple That Contains Character And Color Like
                        ('-',Fore.RED).

    sep           ->   This Parameter Will Set Corners Character And Color.
                        You Can Pass A Character, Default Text Color Will Be Setted.
                        Or You Can Pass A Tuple That Contains Character And Color Like
                        ('-',Fore.RED).

    last_line     ->   This Parameter Will Set Last Line Character And Color.
                        You Can Pass A Character, Default Text Color Will Be Setted.
                        Or You Can Pass A Tuple That Contains Character And Color Like
                        ('-',Fore.RED).

    distance_up   ->   This Parameter Will Set Distance Between Text And First Line.
                        You Can Pass An Integer That Is Line Numbers Of Distance.

    distance_down ->   This Parameter Will Set Distance Between Text And Last Line.
                        You Can Pass An Integer That Is Line Numbers Of Distance.

    length        ->   This Parameter Will Set Number Of Characters In First/Last
                        Line. You Can Pass An Integer That Is Character Count Of First/Last Line.

    p            ->   This Parameter Will Set Print Mode. If Its True It Will Print
                        And If Its False It Will Return Rectangle As String.


Example : 

    * Code

        rect("Hello\nWelcome To Pysha :)",first_line='-',last_line='-',distance_up=2,distance_down=2)
    
    * Output

        ------------------------------
        |                            |
        |                            |
        |           Hello            |
        |    Welcome To Pysha :)     |
        |                            |
        |                            |
        ------------------------------

## banner(text,font="",p=True)

This Function Directly Use pyfiglet Library For Making A Banner.

Args:

    text -> The Text That You Want To Convert To A Banner.

    font -> Target Font From Figlet. If You Pass Empty Font Will Be Default
              Figlet Font.

    p    -> This Parameter Will Set Print Mode. If Its True It Will Print
              And If Its False It Will Return Banner As String.

Example : 

    * Code

        banner("pysha","chunky")
    
    * Output
        ______               __
        |   __ \.--.--.-----.|  |--.---.-.
        |    __/|  |  |__ --||     |  _  |
        |___|   |___  |_____||__|__|___._|
                |_____|

Fonts Are pyfiglet Fonts. You Can see All Fonts In [Here](http://www.figlet.org/examples.html).

## l(char=('=',Fore.RESET),count=30,p=True)

This Function Will Draw A Line In Outpout.

Kwargs:

    char -> You Can Pass (char='-') Then Color Will Be Normal Color. Or
            You Can Pass (char=('-',Fore.[color])) Then Color Will Be [color].
            Default Is ('=',Fore.RESET)

    count -> Count Of Characters That Line Have.

    p     -> This Parameter Will Set Print Mode. If Its True It Will Print
              And If Its False It Will Return Line As String.

## xp(*args,prompt=('',Fore.RESET))

This Function Will pp The Arguments.

You Can Set A Prompt If You Want. ( Prompt Will Not Be pp )

After pp And Prompt It Will Get Input And Returns Input.

You Can Change Prompt Color By Pass (prompt,Fore.[color]) To Prompt.

Kwargs:

    prompt -> You Can Pass (prompt='Enter Your Name : ') And It Will Act As
              input('Enter Your Name : '). Or You Can Pass (prompt=('Name : ',Fore.RED))
              And It Will Print 'Name : ' In Red Color.

Example : 

    * Code

        name = xp("(Fore.RED)[W3LC0M3] To (Fore.GREEN)[T3ST] Application.",prompt=('Name : ',Fore.CYAN))
        pp(name)

    * Output

        _RED ->|W3LC0M3|_ To _GREEN -> |T3ST|_ Application.
        _CYAN -> |Name :|_ (input)
        (input)