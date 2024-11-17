### summary
unknown, extra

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
uint get_random_param_3080(int *output)
{
  int value;
  
  value = get_random(GENERAL_PARAM_3080);
  *output = value + GENERAL_PARAM_3079;
  return 1;
}
```