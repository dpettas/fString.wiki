# Basic Examples
+ UpperCase / LowerCase (Returns Type(Str) )

```fortran 
  Program Main 
    Use fString
    Implicit None 
    Type(Str) :: MyWord 

    MyWord = "Physics Is Like Sex: Sure, It May Give Some Practical Results, But That's Not Why We Do It."
    MyWord = MyWord%UpperCase() 
   
    Print*, MyWord ! Print the string MyWord with Capital Letters
    ! or if you wish 
    Print*, MyWord%LowerCase() ! Print LowerCase of the string MyWord

  End Program Main 

+ Pattern 



```