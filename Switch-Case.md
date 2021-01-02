# Models Of Switch-Case

**Fun Fact : You Can Use All Of These Together :)) ( Model 7 ).**

## Model 1 ( Near Normal Switch-Case )
```
Switch(var).cases({
    Case(5)  : 
        lambda:(
            setattr(Vars,"a","Hello 0"),
            print("Thats It !"),
            print(getattr(Vars,"a"))
        ),
    Case(10) : 
        lambda:(
            setattr(Vars,"a","Hello 1"),
            print("Thats It !"),
            print(getattr(Vars,"a"))
        ),
    Default : 
        lambda:(
            setattr(Vars,"a","Default Hello"),
            print("Thats It !"),
            print(getattr(Vars,"a"))
        )
})
```

## Model 2 ( Without "Case" Or "Default" )
```
Switch(var).cases({
    5:
        lambda: (
            print("Number Wasnt 5.") ,
            print(2)
        ),
    10:
        lambda: (
            print("Number Was 10 !") ,
            print(3)
        )
    lambda:"default":
        lambda:(
            print("Finish")
        )
})

```
## Model 3 ( Without "lambda" And Use Strings )

```
Switch(var).cases({
    Case(5):
        """
            i = 2
            print("Number Wasnt 5.")
            print(i)
        """,
    Case(10):
        """
            i = 2
            print("Number Was 10 !")
            print(i)
        """,
    Case(15):
        """
            i = 2
            print("Number Wasnt 15.")
            print(i)
        """,
    Case(20):
        """
            i = 2
            print("Number Wasnt 20.")
            print(i)
        """,
    Default:
        """
            i = 2
            print("Number Wasnt 20.")
            print(i)
        """
})
```

## Model 4 ( Without "Case" And Use Lambda )
```
Switch(var).cases({
    5:
        [
            lambda num:(print(num)), # Function 
            (5,), # Arguments
            {} # Keywords Arguments
        ],
    10:
        [
            lambda num:(print(num)),
            (10,)
        ],
    Default:
        [
            lambda:print("ok"),
        ]
})
```

## Model 5 ( With A Ready Function And Some Argument And Kwargs. )
```
a = Switch(var)
a.cases({
    5:
        [
            test, # Function Name
            (5,), # Arguments
            {} # Keyword Argguments
        ],
    10:
        [
            test,
            (10,)
        ],
    15:
        [
            test
        ],
    20:
        [
            test,
            (20,)
        ],
})
```

## Model 6 ( Switch-Case + Enum )
```

class Colors(Enum):
    Red = 0
    Green = 1

color = Colors.Red
Switch(color).cases({
    Case(Colors.Red) :
        """
            print("Hello Red")
        """,
    Case(Colors.Green) :
        """
            print("Hello Green")
        """,
    Default:
        """
            print("Hello Alien :/")
        """
})

```

## Model 7 ( Dirty Model :/ )
```
Switch(var).cases({
    Case(5)  : 
        lambda:(
            setattr(Vars,"a","Hello 0"),
            print("Thats It !"),
            print(getattr(Vars,"a"))
        ),
    10 : 
        lambda:(
            setattr(Vars,"a","Hello 1"),
            print("Thats It !"),
            print(getattr(Vars,"a"))
        ),
    Case(15) : 
        """
            name = "Arshia",
            print("Thats It !"),
            print(name)
        """,
    Default : 
        [
            test
        ]
})
```

Thats Fucking Nice Isn't It ? :)