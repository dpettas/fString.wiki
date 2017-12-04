```fortran
  Program Main 
    Use fString 
    Implicit None 
    Type(Str) :: MyStr

    ! IsDigit  : True if the string is Digit (0-9)False if it is not 
    ! IsNumeric: True if the string is a Number,  False if it is not 
    ! IsAlpha  : True if the string is not a digit but alpharithmetic

    !<><><><><><><><><><><><><><><><><><><><><><><><>
    ! Let's set the Str equal to '2' (two)
    !<><><><><><><><><><><><><><><><><><><><><><><><>
    Print*, 'Test 1:'
    Print*, ''
    MyStr = '2'

    Print*, MyStr%IsDigit  () ! True 
    Print*, MyStr%IsNumeric() ! True
    Print*, MyStr%IsAlpha  () ! False

    !<><><><><><><><><><><><><><><><><><><><><><><><>
    ! Let's set the Str equal to '2.d0' (double(two))
    !<><><><><><><><><><><><><><><><><><><><><><><><>
    Print*, 'Test 2:'
    Print*, ''    
    MyStr = '2.d0'

    Print*, MyStr%IsDigit  () ! False 
    Print*, MyStr%IsNumeric() ! True
    Print*, MyStr%IsAlpha  () ! True

    !<><><><><><><><><><><><><><><><><><><><><><><><>
    ! Let's set the Str equal to 'Just_a_Name_1'
    !<><><><><><><><><><><><><><><><><><><><><><><><>
    Print*, 'Test 3:'
    Print*, ''    
    MyStr = 'Just_a_Name_1'

    Print*, MyStr%IsDigit  () ! False 
    Print*, MyStr%IsNumeric() ! False
    Print*, MyStr%IsAlpha  () ! True
  End Program Main 
```