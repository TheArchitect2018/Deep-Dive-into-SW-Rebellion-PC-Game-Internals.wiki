### summary
unknown, random

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 199
| 1         | alliance    | easy       | 199
| 2         | alliance    | medium     | 199
| 3         | alliance    | hard       | 199
| 4         | empire      | easy       | 199
| 5         | empire      | medium     | 199
| 6         | empire      | hard       | 199
| 7         | multiplayer |    -       | 199

### usage
```c++
uint sub_55ae20(int *param_1)
{
  int random;
  
  random = get_random(GENERAL_PARAM_6153); // 199
  *param_1 = random + GENERAL_PARAM_6152;  // 1
  return 1;
}
```

> [!NOTE]
> this function is called after GENERAL_PARAM_6151 is determined to be true in sub_5497f0, which calls sub_5481d0 and finally sub_55ae20

```c++
int sub_5481d0(undefined4 param_1)
{
  // code removed

  uVar2 = sub_55ae20(&local_1c);
  if ((uVar2 == 0) || (uVar1 == 0)) {
    iVar4 = 0;
  }
  else {
    iVar4 = 1;
  }
  
  // code removed
}