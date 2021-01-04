## colorprompt(prompt: str, out = sys.stdout, char_color=fore["reset"])

This Will Act Like Input. But Characters That User Enters Will Be Colored :)

Args :

    prompt      ->   The Text For Print And Wait For Input.
    
    out         ->   Just Standard Output. DO NOT TOUCH THIS :/

    char_color  ->   The Color Of Character. Each Character Will Have This 
                     Color.

## passprompt(prompt: str, out = sys.stdout, mask_color=fore["reset"], mask='*')

This Will Get Password And Replace Characters With A Mask For Example '*'.

Args :

    prompt      ->   The Text For Print And Wait For Input.

    out         ->   Just Standard Output. DO NOT TOUCH THIS :/

    mask_color  ->   The Color Of Mask. For Example You Can Print Red Stars For
                     Each Character :))

    mask        ->   The Mask. Every Character That User Type, Will Be Replaced With
                     This Character :)

## colorize(string: str)

It Will Colorize The Input.

Example :

    colorize("(Fore.GREEN)[Hello !]")

Output :

    Green Foreground -> |Hello !|

Possible Colors:

    fore = {
        "green" : Fore.GREEN,
        "black":Fore.BLACK,
        "red":Fore.RED,
        "yellow":Fore.YELLOW,
        "blue":Fore.BLUE,
        "cyan":Fore.CYAN,
        "light_black":Fore.LIGHTBLACK_EX,
        "light_blue":Fore.LIGHTBLUE_EX,
        "light_cyan":Fore.LIGHTCYAN_EX,
        "light_green":Fore.LIGHTGREEN_EX,
        "light_magenta":Fore.LIGHTMAGENTA_EX,
        "light_red":Fore.LIGHTRED_EX,
        "light_white":Fore.LIGHTWHITE_EX,
        "light_yellow":Fore.LIGHTYELLOW_EX,
        "magenta":Fore.MAGENTA,
        "reset":Fore.RESET,
        "white":Fore.WHITE
    }

    back = {
        "green":Back.GREEN,
        "black":Back.BLACK,
        "red":Back.RED,
        "yellow":Back.YELLOW,
        "blue":Back.BLUE,
        "cyan":Back.CYAN,
        "light_black":Back.LIGHTBLACK_EX,
        "light_blue":Back.LIGHTBLUE_EX,
        "light_cyan":Back.LIGHTCYAN_EX,
        "light_green":Back.LIGHTGREEN_EX,
        "light_magenta":Back.LIGHTMAGENTA_EX,
        "light_red":Back.LIGHTRED_EX,
        "light_white":Back.LIGHTWHITE_EX,
        "light_yellow":Back.LIGHTYELLOW_EX,
        "magenta":Back.MAGENTA,
        "reset":Back.RESET,
        "white":Back.WHITE
    }

    You Can Always Access The Colors Like That :
        pysha.fore[...]
        pysha.back[...]

## loop(cmd: str,mode='p',c=True)

2 Types Of Loop Currently Exists. i(Input) and p(Print) Mode.

    In print mode you can make a print loop like that :

        <i:3>{You Are In _i_ Loop}

    And This Will Be Printed Like That : 

        You Are In 0 Loop
        You Are In 1 Loop
        You Are In 2 Loop

    And In Input Mode You Can Do This :

        <i:3>{Enter _i_ Number : }

    It Will Get 3 Input Like This :

        Enter 0 Number : (input0)
        Enter 1 Number : (input1)
        Enter 2 Number : (input2)

    And Will Return [input0,input1,input2]

    More Options :

        <i:3>{Enter _i++_ Number : }
        <i:3>{Enter _i--_ Number : }
        <i:2,j:2>{Enter Row _i++_ And Column _j++_  Number : }
        <i:2>{Enter (Fore.CYAN)[_i++_] Number : }
    
    Notes :

        Just Maded Maximum For 2 Variables Not More.

## condition(self,check,p=True,**kwargs)

This Function Act As c++ One Line Condition.

    You Can Use This Function Like :

        condition('i > j ? "i Is Grater" : "j Is Grater"',i=20,j=23)

    Output Will Be :

        "j Is Grater"
    
    Notes & Warnings :

        -> '(Quotes) Are Not Working, Always Use "(Double Quotes)

## exe(self,string,priority=0,strip_response=True)

In Progress But This Function Should Get Text Between () Of $(cmd) And Run It In Terminal Then Replace The Output With $(cmd) And Should Get #(cmd) Too And Run It As Python Code And Replace This Output Too. ( You Can Not Use Both Together In Current Verion. )
        
Args : 

    string          ->    The String Pattern That You Want To Make.

    priority        ->    If Its 0 First System Commands Will Replace Then
                                Python Commands Will Replace. And If Its 1 First
                                Python Commands Will Replace Then System Commands
                                Will Be Replaced. Default Is 0.
            
    strip_response  ->     Default Is True. It Wanted To Know That Your
                                    String That Replaced Should Be striped ? ( Remove
                                    Addtion New Lines And Spaces In Start And End Of 
                                    String ? )
        
Example :

    exe("You Current Directory :\n $(dir)\nFinished :)")

## between(string,string_to_check,start_sign='"',end_sign='"',exact=False,case_sensetive=True)

Checks If An String Exists Between Two Characters In Another String.

Args :

    string ->   A Simple String. (We Need To Check If This String Exists
                    In Another String Or Not) For Example If You Want To Check
                    If 'hello' is between " Characters, You Need To Pass hello
                    As This Argument.

    string_to_check ->   A Big String That We Want To Check And Dive In :)
                            For Example 'hello My Name Is Arshia And "hello" Is
                            ok Now As i think :)' And Pass It As This Argument.
        
    start_sign -> This Should Be The Start Character That You Are Looking For.
                    For Example You Can Pass " As This Argument ( Continue Of Previous
                    Part Example ) . But In Another Example That You Want To Check A Tag For
                    Example html Tag You Can Pass "<" As Start.
        
    end_sign -> This Should Be The Start Character That You Are Looking For.
                    For Example You Can Pass " As This Argument ( Continue Of Previous
                    Part Example ) . Continue Of Tag Example You Can Pass ">" As End.
        
    exact -> Basically, Checks For <html> Not <*html*>.This Argument Will Check
                For exact Value. For Example If This Option Was False And You Want
                To Check For Tags In  String "This <html Test Fake Text> Is Ok." It
                Will Return True But If This Option Is True,For That String Will
                Return False. Because It Looks For Exact "<html>" Not < Then Anything
                Then html Then Again Anything And > Character.
        
    case_sensetive -> If Its True, Lower Case Or Upper Case In Words Are Important.
                         For Example If Its True, "Html" Is Different From "html" But
                         If Its False, "Html" And "html" Are Equal.
        

Example :

    1. between(":",'The : Is Not Between "" Chars.','"')
    1. Returns :
        1. False
    2. between(":",'The ":" Is Between "" Chars !','"')
    2. Returns :
        2. True

## between_index(string,string_to_check,start_sign='"',end_sign='"',exact=False,case_sensetive=True,start=0)

    Acts Like Between Function But It Will Return Index Insted Of Boolean Value.

## not_between_index(string,string_to_check,start_sign='"',end_sign='"',case_sensetive=True,start=0)

Reverse Of Between Plus Index Of Target.

Args :

        string ->   A Simple String. (We Need To Check If This String Exists
                    In Another String Or Not) For Example If You Want To Check
                    If 'hello' is not between " Characters, You Need To Pass hello
                    As This Argument.

        string_to_check ->   A Big String That We Want To Check And Dive In :)
                            For Example 'hello My Name Is Arshia And "hello" Is
                            ok Now As i think :)' And Pass It As This Argument.
                
        start_sign -> This Should Be The Start Character That You Are Looking For.
                    For Example You Can Pass " As This Argument ( Continue Of Previous
                    Part Example ) . But In Another Example That You Want To Check Text
                    That Does Not In A Tag For Example html Tag You Can Pass "<" As Start.
        
        end_sign -> This Should Be The Start Character That You Are Looking For.
                    For Example You Can Pass " As This Argument ( Continue Of Previous
                    Part Example ) . Continue Of Tag Example You Can Pass ">" As End.
        
        case_sensetive -> If Its True, Lower Case Or Upper Case In Words Are Important.
                         For Example If Its True, "Html" Is Different From "html" But
                         If Its False, "Html" And "html" Are Equal.
    
Example :

    1. not_between_index(":",'Arshia Said : "Hello ! There Is : Hiding Here :)"','"','"')
    1. Returns :
        1. 12
    2. not_between_index(":",'":" Is Not Out Of "" Sign. But Now : It Is.','"','"')
    2. Returns :
        2. 35

Returns True If Its Found Out Of target Sign, Else Returns False.
Returns True If Its Found In target Text Else, Returns False.

## index_split(string,ind)

Split String By Index.

Example :

    index_split("Hello My Name Is Arshia",10)

Returns :

    ['Hello My N', 'me Is Arshia']

## exception_create(name)

You Can Make Your Custom Exception Like : 
```
a = exception_create("CustomError")
a("An Error Accured")
```
Error That Raise : 

```
exceptions.CustomError: An Error Accured
```