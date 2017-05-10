# List of known SMC keys

For convenience, I moved this list over from https://app.assembla.com/spaces/fakesmc/wiki

| KEY | TYPE | SIZE |  ATTRIBUTES  | DESCRIPTION |
|-----|------|------|--------------|-------------|
|#KEY | ui32 |  4  | K_CONST       | Number of Keys |
|+LKS | flag |  1  | K_FUNC_R      | Returns whether or not lock bits are set.  Returns 3 bit value, where  each bit represents one of the three lock bit regions.  1 => set. |
|AL!  | ui8  |  1  | K_VAR_RW      | Each "1" bit in gui8ALSForced indicates that a certain writable ALS variable has been overridden (i.e., forced) by the host OS or host diagnostics, and that variable should not be written by the SMC again until the applicable bit is cleared in gui8ALSForced. Currently, the used bits are:<ul><li>Bit 0 protects gui16ALSScale<li>Bit 1 protects ui16Chan0 and ui16Chan1 of aalsvALSData<li>Bit 2 protects gui16ALSLux<li>Bit 3 protects fHighGain of aalsvALSData<li>Bit 4 protects gai16ALSTemp[MAX_ALS_SENSORS]</ul>All other bits are reserved and should be cleared to 0. |
|ALA0 | {ala |     | K_VAR_ATOM_RW | ALS analog lux calculation information |
|ALA1 | {ala |     | K_VAR_ATOM_RW | ALS analog lux calculation information |
|ALA2 | {ala |     | K_VAR_ATOM_RW | ALS analog lux calculation information |
|ALA3 | {ala |     | K_VAR_ATOM_RW | ALS analog lux calculation information |
|ALA4 | {ala |     | K_VAR_ATOM_RW | ALS analog lux calculation information |
|ALA5 | {ala |     | K_VAR_ATOM_RW | ALS analog lux calculation information |
|ALAT | {alt |     | K_VAR_ATOM_RW | analog lux calculation thresholds |
|ALI0 | {ali |     | K_CONST       | ALS Sensor 0 Info |
|ALI1 | {ali |     | K_CONST       | ALS Sensor 1 Info |
|ALRV | ui16 |  2  | K_CONST       | ALS/SIL version ID for the application program interface |
|ALSC | {alc |     | K_VAR_ATOM_RW | ALS Configuration (some fields of which are used by the SIL on both ALS and non-ALS systems) |
