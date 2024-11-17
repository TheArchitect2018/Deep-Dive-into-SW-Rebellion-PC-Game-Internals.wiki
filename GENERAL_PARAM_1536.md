unknown

### values

| game_type |   x   | easy  | medium | hard | multiplayer
| ---:      |:---:  |:---:  |:---:   |:---: |:---:
| alliance  |  40   |  40   |  40    |  40  |  40
| empire    |  40   |  40   |  40    |  40  |  40

### usage

```c++
uint sub_55d100(int param_1, int param_2, int *param_3)
{
  *param_3 = (param_2 / GENERAL_PARAM_1536 + 1) * param_1;
  return 1;
}
```