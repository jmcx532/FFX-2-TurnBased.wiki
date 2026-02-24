To force Wait mode, I made the following changes:

1. In FFX-2 there is a config setting that forces Wait Mode if a character is in a sub-menu. By taking control of the flag and the function that writes it, I was able to force Wait Mode for more conditions.
2. If a command has the `com_share` flag enabled, Wait mode will be forced while it's magic animation is playing.
3. Regular Attacks and counterattacks don't respect the `com_share` flag so I had to add special handling for them.


## WaitFlagWriter.cs - Extra wait conditions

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
* If a character is ready, i.e their command window is open -> force Wait mode
* If a character is performing an action -> force Wait mode (used for Attack handling)

_Note: The `num_characters_acting` record is also increased by 1 if a character is in Command wait (has a purple ATB bar.) which was problematic. To fix this, `chant_cost` must be 0 for all commands - the Command wait mechanic is removed._


## WaitFlagWriter.cs - Counterattack handling

In FFX-2 the Berserker dressphere has the `Counterattack`, `Magic Counter` and `Evade and Counter` auto-abilites. When they are performing this counterattack, I force Wait Mode to be active.

The game keeps track of how many targets were hit by the command the character last used, this is also true for the counterattack. This record gets set to 0 when a character starts performing an action, and increase when a hit happens. So the logic is, if this flag is 0, the character is attacking/counterattacking so I force Wait mode.

One catch with this is that some commands do not increase this counter when they are performed, for example, `Escape`, `Scan` or spherechanges. This results in the battle being stuck in Wait mode, and no character can do anything. The `HashSet` contains a list of commands to ignore, which prevents this issue.

```
        for (uint i = 0; i < 31; i++) {
            nint chr_base = h_get_chr_addr(i);
            byte is_active = *(byte*)(chr_base + 0x1784);
            byte state = *(byte*)(chr_base + 0xe68);
            byte num_targets_hit = *(byte*)(chr_base + 0xec2);

            //Are they KOed
            uint status = *(uint*)(chr_base + 0x434);
            bool isAlive = (status & 0x1) == 0;
            if (!isAlive)
                continue; // dead - go to next iteration/character in for loop

            //Attack / counter attack handling
            //for counter-attack handling, I had to monitor a certain flag, but it misbehaves if certain commands are used
            // and the wait flag is stuck because it isn't set correctly. This relates to the yrp_state checks below*
            //check for Escape, Scan, Teleport... ,dresspheres are for when SpecialDressphere dies
            var exceptionCommands = new HashSet<int> {0x3001,0x303D, 0x31EE,0x5001,0x5002,0x5003,0x5004,0x5005,0x5006,0x5007,0x5008,
                                                0x5009,0x500A,0x500B,0x500C,0x500D,0x500E,0x500F,0x5010,0x5011,0x5012,
                                                0x5013, 0x5014, 0x5015, 0x5016, 0x5017, 0x5018, 0x5019,0x501A,0x501B, 0x501C, 0x501D,
                                                0x501E, 0x501F, 0x5020, 0x5021};

            //get YRP (some state flag?) and the last command they performed- used for counterattack handling
            int y_addr = h_get_chr_addr(0);
            byte y_tgts_hit = *(byte*)(y_addr + 0xec2);
            ushort y_last_command = *(ushort*)(y_addr + 0xf3c);

            int r_addr = h_get_chr_addr(1);
            byte r_tgts_hit = *(byte*)(r_addr + 0xec2);
            ushort r_last_command = *(ushort*)(r_addr + 0xf3c);

            int p_addr = h_get_chr_addr(2);
            byte p_tgts_hit = *(byte*)(p_addr + 0xec2);
            ushort p_last_command = *(ushort*)(p_addr + 0xf3c);

            if (
            (y_tgts_hit == 0 && isAlive && !exceptionCommands.Contains(y_last_command)) ||
            (r_tgts_hit == 0 && isAlive && !exceptionCommands.Contains(r_last_command)) ||
            (p_tgts_hit == 0 && isAlive && !exceptionCommands.Contains(p_last_command))
        ) {
                //write submenu open wait flag (DAT_00DF8817)
                FhUtil.set_at<byte>(0x9F8817, 1);
                return 1;
            }
```

