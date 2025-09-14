### summary
Leia Organa's force ranking increment. Max value 32767

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 1
| 1         | alliance    | easy       | 1
| 2         | alliance    | medium     | 1
| 3         | alliance    | hard       | 1
| 4         | empire      | easy       | 1
| 5         | empire      | medium     | 1
| 6         | empire      | hard       | 1
| 7         | multiplayer |    -       | 1

### usage
```c++
uint sub_56e6c0(void *this, void *param_1)
{
  uint uVar1;
  
  uVar1 = sub_592d00(this, param_1);
  if ((uVar1 != 0) && ((this->field168_0xac & 0x10) != 0)) {
    uVar1 = sub_4ed4f0(this, this->field139_0x8e + GENERAL_PARAM_3082, param_1);
  }
  return uVar1;
}
```

value thresholds are:
```
< 20 - Novice
< 80 - Trainee
< 100 - Jedi Student
< 120 - Jedi Knight
>= 120 - Jedi Master
```