### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 100
| 1         | alliance    | easy       | 100
| 2         | alliance    | medium     | 100
| 3         | alliance    | hard       | 100
| 4         | empire      | easy       | 100
| 5         | empire      | medium     | 100
| 6         | empire      | hard       | 100
| 7         | multiplayer |    -       | 100

### usage
```c++
uint sub_53d2f0(int param_1)
{
  return (GENERAL_PARAM_2581 <= param_1);
}

uint sub_4ec6b0(void *this, uint *param_1)
{
  int iVar1;
  uint uVar2;
  
  iVar1 = sub_4ec5b0(this);
  if (iVar1 != 0) {
    uVar2 = sub_53d2f0(this->field137_0x8c);
    if (uVar2 != 0) {
      *param_1 = 1;
      return 1;
    }
  }
  *param_1 = 0;
  return 1;
}
```

> [!NOTE]
> sub_4ec6b0() gets called when constructing the "Future Jedi Discovered" event message in sub_48e560() and also in sub_56f540()