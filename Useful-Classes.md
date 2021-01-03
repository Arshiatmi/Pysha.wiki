## class command

With Having An Instance Of This Class You Can Set mode Like (instance).mode = 'p'/(instance).mode = 'i'.mode Will effects loop function. You Can Use loop,condition And exe Function As They Are Explained In Some Useful Functions Part.

## class PercentPrinter

To Make Instance : 

`a = PercentPrinter(chars=100,pass_color=fore["reset"],loading_color=fore["reset"])`

You Can Use This Methods : 

    a.show(char_ok='#',char_loading='-',end='\n') # Show Percent In Terminal char_ok Is Passed Percent, char_loading Is Percent That Not Arrived And end Is end Of Printed Text.
    a.percent = 20     # Set Percent
    a.increase(5)      # Increase 5 Percent
    a.finish()         # Finish The Percent

