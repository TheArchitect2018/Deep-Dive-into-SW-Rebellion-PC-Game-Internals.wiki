### summary
unknown, max value 16383

### values
game_type |   side      | difficulty | value
| :---:   |   :---:     | :---:      | :---:
| 0       |    -        |   -        | 499
| 1       | alliance    | easy       | 499
| 2       | alliance    | medium     | 499
| 3       | alliance    | hard       | 499
| 4       | empire      | easy       | 499
| 5       | empire      | medium     | 499
| 6       | empire      | hard       | 499
| 7       | multiplayer |   -        | 499

### usage
```c++
uint sub_555750(void *this, void *param_1, void *param_2)
{
  void *pAVar1;
  uint uVar2;
  unknown_structure local_28;

  uVar2 = sub_4f8330(this, param_1, param_2);
  if (uVar2 != 0) {
    pAVar1 = &this->field79_0x58;

    sub_53e9a0(pAVar1, GENERAL_PARAM_7717);  // 1, max value 32767
    sub_53e9e0(pAVar1, GENERAL_PARAM_7718);  // 399, max value 16383

    sub_4fc610(&local_28, param_2);          // copy param_2 to local_28
    local_28.field5_0x14 = sub_4fc4b0();     // calls global function sub_006acdbc()
    
    uVar2 = sub_53e1c0(0x38f, 1, this, pAVar1, &local_28);
    
    sub_4fc690(&local_28); // assign destructor
    
    if (uVar2 != 0) {
      pAVar1 = &this->field80_0x60;
   
      // max values 16383
      sub_53e9a0(pAVar1, GENERAL_PARAM_7719); // 1, max value 32767
      sub_53e9e0(pAVar1, GENERAL_PARAM_7720); // 499, max value 16383

      sub_4fc610(&local_28, param_2);         // copy param_2 to local_28
      local_28.field5_0x14 = sub_4fc4b0();    // calls global function sub_006acdbc()
    
      uVar2 = sub_53e1c0(0x390, 1, this, pAVar1, &local_28);
    
      sub_4fc690(&local_28);  // assign destructor
    }
  }
  return uVar2;
}
```
