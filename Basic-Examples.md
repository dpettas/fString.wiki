# Basic Examples
+ UpperCase / LowerCase (Returns Type(Str) )

```fortran 
  Program Main 
    Use fString
    Implicit None 
    Type(Str) :: MyWord 

    MyWord = "Physics Is Like Sex: Sure, It May Give Some Practical Results, But That's Not Why We Do It."
    MyWord = MyWord%UpperCase() 
    !<><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>
    Print*, MyWord ! Print the string MyWord with Capital Letters
    ! OutPut : PHYSICS IS LIKE SEX: SURE, IT MAY GIVE SOME PRACTICAL RESULTS, BUT THAT'S NOT WHY WE DO IT.
    !<><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>
    ! or if you wish 
    !<><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>
    Print*, MyWord%LowerCase() ! Print LowerCase of the string MyWord
    ! OutPut : physics is like sex: sure, it may give some practical results, but that's not why we do it.
    !<><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>
  End Program Main 
```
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








