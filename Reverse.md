+ Reverse
```fortran
  Program Main
    Use fString
    Implicit None
    Type(Str) :: MyStr


    MyStr="Physics Is Like Sex: Sure, It May Give Some Practical Results, But That's Not Why We Do It."
    !<><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>
    ! Reverses the String
    !<><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>
    MyStr=MyStr%Reverse()
    Print*, MyStr

  End Program Main
```


