**This Is Just Python enum Library.**

## Usage

Make A Class And Make "Enum", As Parent Like :

```
class Colors(Enum):
    Red = 0
    Green = 1
    Yellow = 2
    White = 3
```

And You Can Access Them Like : 

```
print(Colors.Red)         # Colors.Red
print(Colors.Red.name)    # Red
print(Colors.Red.value)   # 0
```