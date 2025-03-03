## Focuser Box

> The black box mounted on the side of the spider.

IO:
 * 12 V - 24 V
 * USB (extender on cable "T2")
 * Custom focuser port
   - D-sub 9
   - Pinout: 
     ```
     1. GND / shield
     2. limit switch
     3. limit switch
     4. N/C
     5. GND / shield
     6. stepper coil
     7. stepper coil
     8. stepper coil
     9. stepper coil
     ```
     ```
      \ 1 2 3 4 5 /
       \ 6 7 8 9 /
     ```

# Limit switches
   - normally closed
   - connected to GND
   - required for operation

 
# Reset Hat

> That Strange Small Hat on ICSP Port on Arduino Nano.

  - two functions:
     - prevents reset of Arduino when serial connection is opened
     - allows Arduino to reset itself via an IO pin
  - reasons:
     - used to be required before we started to write position into EEPROM
     - now not very necessary (API keeps a serial connection open)
        - but nice to have, prevents abrupt stops in some edge cases


# Oper / Prog Switch

 - Enables / disables the Reset Hat
 - `Oper.` - enabled, for normal operation
 - `Prog.` - disabled, allows flashing of Arduino without needing to open the box



