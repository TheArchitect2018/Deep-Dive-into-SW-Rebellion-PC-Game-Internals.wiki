unknown, max value

### values

| game_type |   x   | easy  | medium | hard | multiplayer
| ---:      |:---:  |:---:  |:---:   |:---: |:---:
| alliance  |  10   |  10   |  10    |  10  |  10
| empire    |  10   |  10   |  10    |  10  |  10

### usage

```c++

int sub_53ca20(int min_value, int max_value)
{
  int random_value;
  
  random_value = get_random(max_value - min_value);
  return random_value + min_value;
}

int sub_55d140(int param_1, uint *param_2)
{
  int iVar1;
  
  iVar1 = sub_53ca20(GENERAL_PARAM_1538, GENERAL_PARAM_1539);
  *param_2 = (param_1 < iVar1);
  return 1;
}

```