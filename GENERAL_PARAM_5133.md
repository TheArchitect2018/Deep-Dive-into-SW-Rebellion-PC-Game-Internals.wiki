### summary
used when picking items from [CMUNHQTB.DAT](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/CMUNHQTB.DAT), maximum value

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
uint sub_55bd20(uint *table_id, int *min_units, int *max_units)
{
  *table_id = CMUNHQ_TABLE;
  *min_units = GENERAL_PARAM_5132;
  *max_units = GENERAL_PARAM_5133;
  return 1;
}
```

the above gets called when seeding the galaxy. the logic can be found in sub_519f90() and looks like this:

```c++
  table_id = 0;
  min_units = 0;
  max_units = 0;

  uVar1 = sub_55bd20(&table_id, &min_units, &max_units);
  uVar1 = sub_51b090(system, table_id, min_units, max_units, param_1); // min_units <= max_units add to system
```