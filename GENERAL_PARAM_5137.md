### summary
used when picking items from [CMUNAFTB.DAT](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/CMUNAFTB.DAT), maximum value

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 2
| 1         | alliance    | easy       | 2
| 2         | alliance    | medium     | 2
| 3         | alliance    | hard       | 2
| 4         | empire      | easy       | 2
| 5         | empire      | medium     | 2
| 6         | empire      | hard       | 2
| 7         | multiplayer |    -       | 2

### usage
```c++
uint sub_55bd80(uint *table_id, int *min_units, int *max_units)
{
  *table_id = CMUNAF_TABLE;
  *min_units = GENERAL_PARAM_5136;
  *max_units = GENERAL_PARAM_5137;
  return 1;
}
```

the above gets called when seeding the galaxy. the logic can be found in sub_51a100() and looks like this:

```c++
  table_id = 0;
  min_units = 0;
  max_units = 0;

  uVar1 = sub_55bd80(&table_id, &min_units, &max_units);
  uVar1 = sub_51b090(system, table_id, min_units, max_units, param_1); // min_units <= max_units add to system
```