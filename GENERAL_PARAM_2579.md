### summary
unknown

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 60
| 1         | alliance    | easy       | 60
| 2         | alliance    | medium     | 60
| 3         | alliance    | hard       | 60
| 4         | empire      | easy       | 60
| 5         | empire      | medium     | 60
| 6         | empire      | hard       | 60
| 7         | multiplayer |    -       | 60

### usage
```c++
uint sub_53d2b0(int param_1)
{
  return (GENERAL_PARAM_2579 <= param_1);
}

int sub_004ecd70(void *this, int param_1, void *param_2)
{
   // code excluded

        if ((iVar1 != 0) && (param_2->field1_0x4 == 0xffffffff)) {
          uVar2 = sub_53d2b0(this->field134_0x8c);
          if (uVar2 == 0) {
            local_14[0] = 0x30;
            local_14[1] = 6;
            copy_from(param_2, local_14);
          }
        }

   // code excluded
}
```