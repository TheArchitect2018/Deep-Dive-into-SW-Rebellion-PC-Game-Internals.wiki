### summary
used in galaxy seeding, appears to be picking popular support based on system control

### values
| game_type |   side      | difficulty | value
| :---:     |   :---:     | :---:      | :---:
| 0         |    -        |    -       | 10
| 1         | alliance    | easy       | 10
| 2         | alliance    | medium     | 10
| 3         | alliance    | hard       | 10
| 4         | empire      | easy       | 10
| 5         | empire      | medium     | 10
| 6         | empire      | hard       | 10
| 7         | multiplayer |    -       | 10

### usage
```c++
uint sub_55c3c0(int base_value, int offset_value, uint current_side, int main_multiplier, int aux_multiplier, void *result_object) {
  bool is_valid_side = 1;

  // check if the current side is valid (1 = alliance, 2 = empire, 3 = neutral)
  if ((current_side < 1) || (current_side > 3)) {
      is_valid_side = 0;
  }

  // ensure the side is not neutral
  if (is_valid_side != 0) {
      is_valid_side = (current_side != 3);
  }

  if (is_valid_side != 0) {
    *((uint *)result_object) = 0;
    sub_55c5d0(result_object); // reset the result object

    uint side_bias = (base_value <= offset_value) + 1; // 1 = alliance bias, 2 = empire bias

    int effective_multiplier_main, effective_multiplier_aux, adjusted_multiplier;

    if (side_bias == 1) {                                     // alliance
        base_value = SIDE_PARAM_5138_ALLIANCE;                // 100
        offset_value = SIDE_PARAM_5140_EMPIRE;                // 0
        adjusted_multiplier = main_multiplier;                
        effective_multiplier_main = SIDE_PARAM_5139_ALLIANCE; // 150–400
        effective_multiplier_aux = SIDE_PARAM_5141_EMPIRE;    // 100
    } 
    else {                                                    // empire
        base_value = SIDE_PARAM_EMPIRE_BASE;                  // 100
        offset_value = SIDE_PARAM_ALLIANCE_BASE;              // 0
        adjusted_multiplier = aux_multiplier;                 
        effective_multiplier_main = SIDE_PARAM_5139_EMPIRE;   // 150–400
        effective_multiplier_aux = SIDE_PARAM_5141_ALLIANCE;  // 100
    }

    int final_adjustment = 0;

    if (base_multiplier != 0) {
        // Calculate percentages
        uint calculated_main = sub_53c8d0(effective_multiplier_main, base_multiplier - offset_multiplier, base_multiplier);
        uint calculated_aux = sub_53c8d0(effective_multiplier_aux, base_multiplier - offset_multiplier, base_multiplier);

        // Compute adjusted values
        main_adjustment = calculated_main + base_value;
        aux_adjustment = (effective_multiplier_aux + offset_value) - calculated_aux;
    }

    uint final_main_percentage = sub_53c8f0(adjusted_multiplier, main_adjustment);
    uint final_aux_percentage = sub_53c8f0(aux_multiplier, aux_adjustment);

    uint result_percentage = (side_bias == current_side) ? final_aux_percentage : final_main_percentage;

    // determine the adjustment range
    int adjustment_result = (result_percentage * 2 - final_aux_percentage) / GENERAL_PARAM_5152; // adjustment divisor 10
    if (adjustment_result < 0) {
        adjustment_result = -adjustment_result;

        // Handle neutral cases
        if (current_side == 3) {
            current_side = 3;
        } else {
            current_side = 2 - (current_side != 1); // alliance: 1, empire: 2
        }
    }

    // determine side-specific limits and clamp values
    int side_clamp_limit = (current_side == 1) ? SIDE_PARAM_5137_ALLIANCE : SIDE_PARAM_5137_EMPIRE; // 20
    // sub_53c850: return min_value(adjustment_result, max_value(0, side_clamp_limit))
    adjustment_result = sub_53c850(adjustment_result, 0, side_clamp_limit);

    (result_object->field4_0x4).field10_0x10 = current_side;
    (result_object->field4_0x4).field11_0x14 = adjustment_result;

    if (current_side == 3) {
        adjustment_result = 3; // neutral
    } else {
        adjustment_result = 2 - (current_side != 1);
    }

    uint side_type_param = (adjustment_result == 1) ? SIDE_PARAM_5136_ALLIANCE : SIDE_PARAM_5136_EMPIRE; // 101

    (result_object->field4_0x4).field_0x8 = adjustment_result;
    (result_object->field4_0x4).field_0xc = side_type_param;
  }

  return is_valid_side;
}
```

