```fortran
  Program Main 
    Use fString 
    Implicit None 
    Type(Str) :: MyStr

    MyStr = "MyFile1.DAT,MyFile4.DAT,MyFile2.DAT,MyFile3.DAT"

    !<><><><><><><><><><><><><><><><><><><><><><><><><><><><><>
    ! MyFile4.DAT does not follow the sequence so we want to 
    ! Remove from the String 
    !<><><><><><><><><><><><><><><><><><><><><><><><><><><><><>

    MyStr = MyStr%Remove('MyFile4.DAT,')

    Print*, MyStr
    ! OutPut: MyFile1.DAT,MyFile2.DAT,MyFile3.DAT
  End Program Main 
```