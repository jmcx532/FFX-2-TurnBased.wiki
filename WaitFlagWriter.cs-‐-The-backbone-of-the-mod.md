In FFX-2 there is a config setting that forces Wait Mode if a character is in a sub-menu. 

By taking control of the flag and the function that writes it, I was able to force Wait Mode for more conditions.

## Extra wait conditions

```
        //number of allies ready variable/flag (DAT_011B7480)
        int num_allies_ready = FhUtil.get_at<byte>((nint)0xDB7480);

        if (num_allies_ready != 0) {
            FhUtil.set_at<byte>(0x9F8817, 1);
            return 1;
        }
        
        //number of characters acting at 0xDF7903
        int num_characters_acting = FhUtil.get_at<byte>((nint)0x9F7903);
        if (num_characters_acting != 0) {
            FhUtil.set_at<byte>(0x9F8817, 1);
            return 1;
        }
```
