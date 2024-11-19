### summary
unknown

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
int sub_56cd90(void *this, int param_1, int param_2, int param_3, void *param_4)
{
  int iVar1;
  void *pvVar2;
  uint success;
  uint *puVar3;
  int iVar4;
  int *piVar5;
  int iVar6;
  bool bVar7;
  node_struct node;
  
  iVar1 = param_3;
  iVar6 = 1;
  param_3 = 0;
  
  success = sub_53ca50(param_2); // get_random(99) < param_2
  pvVar2 = param_4;
  if (success != 0) {
    iVar1 = 1;
    iVar6 = sub_520a40(this, 3, param_4);
    iVar1 = param_1;
    bVar7 = iVar6 != 0;

    iVar6 = (**(code **)(*(int *)param_1 + 0x1d8))(); // callback
    if (iVar6 != 0) {

      iVar6 = sub_5328a0(iVar1, *(iVar1 + 0x62) + GENERAL_PARAM_6170, pvVar2);
      if ((iVar6 == 0) || (!bVar7)) {
        bVar7 = false;
      }
      else {
        bVar7 = true;
      }

      iVar6 = sub_5326a0(iVar1, *(iVar1 + 0x5a) + GENERAL_PARAM_6169, pvVar2);
      if ((iVar6 == 0) || (!bVar7)) {
        bVar7 = false;
      }
      else {
        bVar7 = true;
      }
    }

    param_3 = 0;

    iVar6 = sub_5852a0(this, &param_3);
    if ((iVar6 == 0) || (!bVar7)) {
      bVar7 = false;
    }
    else {
      bVar7 = true;
    }

    if (param_3 != 0) {

      puVar3 = make_id(iVar1, &param_1);

      iVar6 = (**(code **)(*(int *)param_3 + 0x210))(puVar3, pvVar2); // callback
      if ((iVar6 == 0) || (!bVar7)) {
        bVar7 = false;
      }
      else {
        bVar7 = true;
      }
    }

    param_2 = 0;
    success = sub_520210(this, &param_2);
    if ((success == 0) || (!bVar7)) {
      iVar6 = 0;
    }
    else {
      iVar6 = 1;
    }

    if (param_2 != 0) {

      find_major_minor_characters(&node, param_2, 1);

      link_list_insert_node(&node);
      while (node.next_node != NULL) {

        iVar4 = link_list_get_next_node(&node);

        if ((*(iVar4 + 0xac) & 1) != 0) {

          puVar3 = make_id(iVar1, &param_1);

          piVar5 = link_list_get_next_node(&node);

          iVar4 = (**(code **)(*piVar5 + 0x210))(puVar3, param_4); // callback
          if ((iVar4 == 0) || (iVar6 == 0)) {
            iVar6 = 0;
          }
          else {
            iVar6 = 1;
          }
        }
        link_list_find_valid_node(&node);
      }
      sub_4f1a70(&node);
    }
  }
  return iVar6;
}

```