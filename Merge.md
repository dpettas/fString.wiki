```fortran
Program Main 
  Use fString
  Implicit None 
  Type(Str)                     :: MyStr
  Type(Str)                     :: Component1
  Type(Str)                     :: Component2
  Character(len=:), Allocatable :: MyChar

  Component1 = " First  Component "
  Component2 = " Second Component "
  MyChar     = " My_Character "
  !<><><><><><><><><><><><><><><><><><><><><>
  ! Merge Type(Str) and Type(Str)
  !<><><><><><><><><><><><><><><><><><><><><>

  MyStr = Component1//Component2
  Print*, MyStr
  !OutPut: First  Component Second Component 
  !<><><><><><><><><><><><><><><><><><><><><>
  ! Merge Character and Type(Str)
  !<><><><><><><><><><><><><><><><><><><><><>
  MyStr = MyChar    // Component2
  Print*, MyStr
  !OutPut:  My_Character Second Component
  !<><><><><><><><><><><><><><><><><><><><><>
  ! Merge Type(Str) and Character
  !<><><><><><><><><><><><><><><><><><><><><>
  MyStr = Component1 // MyChar
  Print*, MyStr
  ! OutPut: First  Component  My_Character 
End Program Main
```