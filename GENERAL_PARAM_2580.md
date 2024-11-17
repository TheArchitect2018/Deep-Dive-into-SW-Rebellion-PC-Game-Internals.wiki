### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 80
| 1         | alliance    | easy       | 80
| 2         | alliance    | medium     | 80
| 3         | alliance    | hard       | 80
| 4         | empire      | easy       | 80
| 5         | empire      | medium     | 80
| 6         | empire      | hard       | 80
| 7         | multiplayer |    -       | 80

### usage
```c++
uint  sub_53d2d0(int param_1)
{
  return (GENERAL_PARAM_2580 <= param_1);
}

uint sub_4ee410(void *this, void *param_1)
{
  int iVar1;
  uint uVar2;
  
  iVar1 = sub_4ec5b0(this);
  if (iVar1 != 0) {
    uVar2 = sub_53d2d0(this->field134_0x8c);
    if ((((uVar2 != 0) && ((this->field114_0x78 & 0x80) == 0)) && (iVar1 = 1, (this->field74_0x50 & 1) != 0)) && ((*(byte *)&this->field165_0xac & 1) == 0)) goto LAB_004ee44c;
  }
  iVar1 = 0;
LAB_004ee44c:
  uVar2 = sub_4ede40(this, iVar1, param_1);
  return uVar2;
}
```