```fortran
  Program Main 
    Use fString 
    Implicit None 
    Type(Str)                           :: MyStr
    Type(Str), Dimension(:),Allocatable :: Word
    
    MyStr = "Look If You Had One Shot One Opportunity ..."

    !<><><><><><><><><><><><><><><><><><><><><><><><><><><>
    ! Let's say we want to split a string into substrings
    ! that are separated by a single space ' '
    !<><><><><><><><><><><><><><><><><><><><><><><><><><><>
    
    Word = MyStr%Split()
    Print*,'Number of Words:', Size(Word)
    Print*, Word(1)
    Print*, Word(2)
    Print*, Word(3)
    Print*, Word(4)
    Print*, Word(5)
    Print*, Word(6)
    Print*, Word(7)
    Print*, Word(8)
    Print*, Word(9)
    !OutPut:
    ! Number of Words:           9
    ! Look
    ! If
    ! You
    ! Had
    ! One
    ! Shot
    ! One
    ! Opportunity
    ! ...
    !<><><><><><><><><><><><><><><><><><><><><><><><><><><>
    ! If we want the separate the string using another 
    ! separator then we use the optional argument 
    ! Sep 
    !<><><><><><><><><><><><><><><><><><><><><><><><><><><>
    MyStr = "Re = 1.000,Ka = 200.0000,De = 1.d+2,Angle = 1.e-8"

    Word = MyStr%Split(Sep=',')
    Print*,'Number of Words:', Size(Word)
    Print*, Word(1)
    Print*, Word(2)
    Print*, Word(3)
    Print*, Word(4)
    !OutPut:    
    ! Number of Words:           4
    ! Re = 1.000
    ! Ka = 200.0000
    ! De = 1.d+2
    ! Angle = 1.e-8
  End Program Main 
```