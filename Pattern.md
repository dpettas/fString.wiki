```fortran
  Program Main 
    Use fString 
    Implicit None 
    Type(Str)                           :: MyStr
    Type(Str), Dimension(:),Allocatable :: Name
    
    MyStr = "My First Name is foo and my last name is bar."
    !<><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>
    ! Assume that we want to extract a specific value from a string 
    ! So we use the method Pattern with a substring that contains the 
    ! Pattern. We place the {} characters in the position that the critical
    ! value exists.
    !<><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>
    Name = MyStr%Pattern("My First Name is {} and my last name is {}.")

    Print*, Name(1)
    Print*, Name(2)
    !OutPut: 
    ! foo
    ! bar
  End Program Main 
```