```fortran
  Program Main 
    Use fString 
    Implicit None 
    Type(Str)                           :: MyStr
    Type(Str)                           :: DummyLine
    Type(Str), Dimension(:),Allocatable :: Name
    
    !<><><><><><><><><><><><><><><><><><><><><><><><>
    ! This Operator Copies Integer Times the Context
    ! Of a String
    !<><><><><><><><><><><><><><><><><><><><><><><><>
    MyStr     = '<>'
    DummyLine = 20*MyStr
    DummyLine =    MyStr*20

    Print*, DummyLine
    ! OutPut: <><><><><><><><><><><><><><><><><><><><>
  End Program Main 
```