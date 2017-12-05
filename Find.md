```fortran

  Program Main 
    Use fString 
    Implicit None 
    Type(Str)                           :: MyStr
    Integer, Dimension(:),Allocatable   :: Pos
    
    MyStr = 'MyFile1.dat,MyFile2.dat,MyFile3.dat,MyFile4.dat'
    !<><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>
    ! Let's say that we want to find the position of a substring 
    ! in a string
    !<><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>   
    Pos = MyStr%Find(Sub='My')
    Print*, Pos
    ! OutPut: 1  13  25  37
    !<><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>
    ! If we want to find the position of a substring in a specific 
    ! region inside the string we use the optional arguments 
    ! Start and End 
    !<><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>   
    Pos = MyStr%Find(Sub='My',Start=1,End = 23)
    Print*, Pos
    ! OutPut: 1  13 
  End Program Main 
```
** The method Find returns -1 if it could not find any position of the substring inside the string