### summary
called to adjust popular support after a fleet initiates a blockade or ends a blockade. (needs more investigation)

### values
| game_type |   side      | difficulty | ALLIANCE | empire
| :---:     |   :---:     | :---:      | :---:    | :---:
| 0         |    -        |    -       | 400      | 400 
| 1         | alliance    | easy       | 400      | 200 
| 2         | alliance    | medium     | 200      | 150 
| 3         | alliance    | hard       | 400      | 100 
| 4         | empire      | easy       | 200      | 400 
| 5         | empire      | medium     | 150      | 400 
| 6         | empire      | hard       | 100      | 400 
| 7         | multiplayer |    -       | 400      | 400 

### usage
```c++
uint sub_55c3c0(int base_value, int offset_value, uint side, int primary_multiplier, int auxiliary_multiplier, void *result_object) 
{
  int delta_value;
  uint main_percentage;
  uint aux_percentage;
  uint selected_side_param;
  int current_multiplier;
  int base_to_use;
  uint side_bias;
  int adjusted_value;
  int main_multiplier;
  int intermediate_result;
  uint is_valid_side;
  int active_multiplier;
  
  base_to_use = offset_value;
  adjusted_value = base_value;
  intermediate_result = 0;

  // check if the current side is valid (1 = alliance, 2 = empire, 3 = neutral)
  if ((side < 1) || (is_valid_side = 1, 3 < side)) {
      is_valid_side = 0;
  }

  // ensure side is not neutral
  if (is_valid_side != 0) {
    is_valid_side = (side != 3);
  }

  if (is_valid_side != 0) {
    *result_object = 0;
    sub_55c5d0(result_object); // reset the result object

    side_bias = (base_value <= offset_value) + 1;
    
    if (side_bias == 1) {                            // alliance side
      base_value = SIDE_PARAM_5138_ALLIANCE;         // 100
      offset_value = SIDE_PARAM_5140_EMPIRE;         // 0
      active_multiplier = primary_multiplier;
      delta_value = base_to_use;
      main_multiplier = SIDE_PARAM_5139_ALLIANCE;    // mixed values 150–400
      current_multiplier = SIDE_PARAM_5141_EMPIRE;   // 100
      base_to_use = adjusted_value;
    } 
    else {                                           // empire side
      offset_value = SIDE_PARAM_5140_ALLIANCE;       // 0
      base_value = SIDE_PARAM_5138_EMPIRE;           // 100
      active_multiplier = auxiliary_multiplier;
      delta_value = adjusted_value;
      main_multiplier = SIDE_PARAM_5139_EMPIRE;      // mixed values 150–400
      current_multiplier = SIDE_PARAM_5141_ALLIANCE; // 100
      auxiliary_multiplier = primary_multiplier;
    }

    adjusted_value = 0;

    if (base_to_use != 0) {
      // calculate percentage 0 - base_to_use
      main_percentage = sub_53c8d0(main_multiplier, base_to_use - delta_value, base_to_use);
      intermediate_result = main_percentage + base_value;
      // calculate percentage 0 - base_to_use
      main_percentage = sub_53c8d0(current_multiplier, base_to_use - delta_value, base_to_use);
      adjusted_value = (current_multiplier + offset_value) - main_percentage;
    }

    // calculate percentage 0 - 100
    uint calculated_primary = sub_53c8f0(active_multiplier, intermediate_result);
    uint calculated_auxiliary = sub_53c8f0(auxiliary_multiplier, adjusted_value);
    uint final_result = calculated_primary;

    if (side_bias == side) {
      final_result = calculated_auxiliary;
      calculated_auxiliary = calculated_primary;
    }

    // adjusted_value is re-used here, perhaps by compiler or by developer
    adjusted_value = (final_result * 2 - calculated_auxiliary) / GENERAL_PARAM_5152; // divide by 10
    
    if (adjusted_value < 0) {
      adjusted_value = -adjusted_value;

      if (side == 3) {
          side = 3;
      } else {
          side = 2 - (side != 1);
      }
    }

    base_to_use = (side != 1) ? SIDE_PARAM_5137_EMPIRE : SIDE_PARAM_5137_ALLIANCE; // 20

    // adjusted_value = std::min(base_to_use, std::max(0, adjusted_value));
    adjusted_value = sub_53c850(adjusted_value, 0, base_to_use);

    (result_object->field4_0x4).field10_0x10 = side;
    (result_object->field4_0x4).field11_0x14 = adjusted_value;

    // adjusted_value is re-used here, perhaps by compiler or by developer
    if (side == 3) {
        adjusted_value = 3;
    } else {
        adjusted_value = 2 - (side != 1);
    }

    selected_side_param = (adjusted_value != 1) ? SIDE_PARAM_5136_EMPIRE : SIDE_PARAM_5136_ALLIANCE; // 101

    (result_object->field4_0x4).field_0x8 = adjusted_value;
    (result_object->field4_0x4).field_0xc = selected_side_param;
  }

  return is_valid_side;
}
```
