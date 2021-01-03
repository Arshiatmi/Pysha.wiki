## class command

With Having An Instance Of This Class You Can Set mode Like (instance).mode = 'p'/(instance).mode = 'i'.mode Will effects loop function. You Can Use loop,condition And exe Function As They Are Explained In Some Useful Functions Part.

## class PercentPrinter

To Make Instance : 

`a = PercentPrinter(chars=100,pass_color=fore["reset"],loading_color=fore["reset"])`

```
chars           ->    Number Of Characters For Percent That Will Be Printed. ( Default Is 100 )
pass_color      ->    The Color Of Percent Character That Passed. ( Default Is fore["reset"] )
loading_color   ->    The Color Of Percent Character That Not Passed. ( Default Is fore["reset"] )
```

You Can Use This Methods : 

    a.show(char_ok='#',char_loading='-',end='\n') # Show Percent In Terminal char_ok Is Passed Percent, char_loading Is Percent That Not Arrived And end Is end Of Printed Text.
    a.percent = 20     # Set Percent
    a.increase(5)      # Increase 5 Percent
    a.finish()         # Finish The Percent

## class Auth

To Make An Instance : 

`a = Auth(first_prompt="Enter Your Username : ",second_prompt="Enter Your Password : ",mode=0,mask='*')`

```
first_prompt         ->    First Prompt That Should Be Printed. For Example You Can Get Username In First Prompt.

second_prompt        ->    Second Prompt That Should Be Printed. For Example You Can Get Password In Second Prompt.

mode                 ->    mode Can Be 0,1,2.0 Will Not Show Password ( Second Prompt ).
                           1 Will Replace Input Character With A Mask Like '*'.
                           2 Will Be Act Like Normal input Function.

mask                 ->    The Color Of Percent Character That Not Passed. ( Default Is fore["reset"] )
```

You Can Use This Method : 

    a.auth(c=True,mask_color=fore["reset"],inp_color=fore["reset"],mask='*') -> 
        Argumets : 
            c           ->  If Its True colorize Function Will Be Executed On Prompts.
            mask_color  ->  Set Color For Password Mask.
            inp_color   ->  Set Color For Username Mask.
            mask        ->  Set Mask Character.