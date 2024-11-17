unknown

### values

| game_type |   x   | easy  | medium | hard | multiplayer
| ---:      |:---:  |:---:  |:---:   |:---: |:---:
| alliance  |  8    |  8    |  8     |  8   |  8
| empire    |  8    |  8    |  8     |  8   |  8

### usage

```c++
uint sub_55d350(int param_1, int *param_2)
{
  uint uVar1;
  
  *param_2 = 0;
  if (0 < param_1) {
    do {
    
      uVar1 = check_probability_success(GENERAL_PARAM_517);
      param_1--;
      *param_2 = *param_2 + (uVar1 != 0);
    
    } while (param_1 != 0);
  }
  return 1;
}

```