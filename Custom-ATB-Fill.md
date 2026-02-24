In vanilla FFX-2, ATB gauges fill up slowly over time.

This mod instead checks which character's are eligible for ATB Fill and records their `ATB Time remaining` values. The lowest of these values is deducted from ALL character's `ATB time remaining` so that the character who is closest to having a turn receives one, and the other characters progress towards getting their next turn.

```
public void custom_atb_progress() {
        //define an array will hold a flag for each character that says whether their ATB can charge or not
        int[] can_fill_array = new int[31];
        //an array to hold each characters time until ATB full value
        int[] atb_timer_values = new int[31];
        

        //fill up arrays
        for (int i = 0; i < can_fill_array.Length; i++) {
            int chr_base_addr = h_get_chr_addr((uint)i);
            can_fill_array[i] = h_bravo_fx(chr_base_addr);
            atb_timer_values[i] = *(int*)(chr_base_addr + 0x9d8);

        }

        // Find lowest time remaining value of the characters whos ATBS are allowed to charge
        int winningIndex = -1;
        int bestValue = int.MaxValue;
        //cycle through the chr can_fill array
        for (int i = 0; i < can_fill_array.Length; i++) {
            //where the character is allowed to fill, update time remaining variable
            if (can_fill_array[i] == 1) {
                int time_remaining = atb_timer_values[i];
                //if the time remaining is lower than the current lowest recorded, update with the new lowest
                if (time_remaining < bestValue) {
                    bestValue = time_remaining;
                    winningIndex = i;
                }
            }
        }

        //update ATBs
        //If a at least 1 character's ATB is allowed to fill then
        if (winningIndex != -1) {
            //cycle through the Can_Fill array
            for (int i = 0; i < can_fill_array.Length; i++) {
                /*where the character's ATB is allowed to fill, get their address and subtract the smallest
                 * ATB Time remaining for all characters from their remaining ATB time*/
                if (can_fill_array[i] == 1) {
                    int chr_addr = h_get_chr_addr((uint)i);
                    *(int*)(chr_addr + 0x9d8) = *(int*)(chr_addr + 0x9d8) - bestValue;
                }
            }
        }
        else {
            _fill_logger.Info("No characters eligible for ATB fill.");
        }
        //logging  
        //_fill_logger.Info("Can fill array: " + string.Join("", can_fill));
        //_fill_logger.Info("ATB remaining: " + string.Join(" / ", atb_timer_values));
    }
```