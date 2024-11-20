### summary
system raw materials, maximum

### values
game_type |   side      | difficulty | value
| :---:   |   :---:     | :---:      | :---:
| 0       |    -        |   -        | 15
| 1       | alliance    | easy       | 15
| 2       | alliance    | medium     | 15
| 3       | alliance    | hard       | 15
| 4       | empire      | easy       | 15
| 5       | empire      | medium     | 15
| 6       | empire      | hard       | 15
| 7       | multiplayer |   -        | 15

### usage
```c++
int sub_557e20(int param_1) 
{
  int value;
  
  value = get_random(GENERAL_PARAM_7724);
  
  // std::min(GENERAL_PARAM_7712, std::max(GENERAL_PARAM_7711, value + GENERAL_PARAM_7723)
  value = sub_53c850(value + GENERAL_PARAM_7723, GENERAL_PARAM_7711, GENERAL_PARAM_7712);

  // std::min(param_1, std::max(GENERAL_PARAM_7711, value))
  value = sub_53c850(value, GENERAL_PARAM_7711, param_1);

  return value;
}
```

```c++
int sub_558140(int param_1)
{
  int value;
  
  value = get_random(GENERAL_PARAM_7729);
 
  // std::min(GENERAL_PARAM_7712, std::max(GENERAL_PARAM_7711, value + GENERAL_PARAM_7728))
  value = sub_53c850(value + GENERAL_PARAM_7728, GENERAL_PARAM_7711, GENERAL_PARAM_7712);
  
  // std::min(param_1, std::max(GENERAL_PARAM_7711, value))
  value = sub_53c850(value, GENERAL_PARAM_7711, param_1);

  return value;
}
```

see [RESRCTB.DAT](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/RESRCTB.DAT)