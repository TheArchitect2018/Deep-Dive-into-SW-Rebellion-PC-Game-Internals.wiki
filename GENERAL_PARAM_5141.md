### summary
used when picking items from [FACLHQTB.DAT](https://github.com/TheArchitect2018/Deep-Dive-into-SW-Rebellion-PC-Game-Internals/wiki/FACLHQTB.DAT), maximum value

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
int sub_55bde0(uint *param_1, int *param_2, int *param_3)
{
  *param_1 = FACLHQ_TABLE;
  *param_2 = GENERAL_PARAM_5140;
  *param_3 = GENERAL_PARAM_5141;
  return 1;
}
```

the above gets called when seeding the galaxy. the logic can be found in sub_519880() and looks like this:

```c++
  table_id = 0;
  min_units = 0;
  max_units = 0;

  uVar1 = sub_55bde0(&table_id, &min_units, &max_units);
  uVar1 = sub_51b090(system, table_id, min_units, max_units, param_1); // min_units <= max_units add to system
```