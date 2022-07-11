# LED Strip
https://learn.adafruit.com/adafruit-neopixel-uberguide/arduino-library-use

# Serial Protocol Idea
_originated from [this issue](https://github.com/nikcani/smart-inventory/issues/4#issuecomment-1123724680)_

## ESP to PI
One operation per line.

### Code Example
`Serial.println("button_left_pressed");`

### Operations
- button_left_pressed
- button_right_pressed
- **confirm_operations** *maybe not needed for the demo implementation*
    - confirm_display_print
    - confirm_display_clear
    - confirm_display_color
    - confirm_led_clear_all
    - confirm_led_turn_off
    - confirm_led_turn_on
    - confirm_lock_close
    - confirm_lock_open

## PI to ESP
One communication package contains three lines that are each 16 characters (bytes) long.  
The first line contains the operation prefixed with a control character to identify if the received line is an operation. The following two lines will be interpreted as data.

*The control character has to be defined and will be represented as an X in the following  text.*

Whitespaces will be used as fill in characters for operation or data lines that are shorter than 16 to make them long enough.

### Operations
```
"Xoperation      "
"DATAdataDATAdata"
"dataDATAdataDATA"

"Xdisplay_print  "
"HELLO WORLD!    "
"YES           NO"

"Xdisplay_clear  "
"                "
"                "

"Xdisplay_color  "
"255 000 000     "
"                "

"Xli_clear_all   " // li = LightIndicator
"                "
"                "

"Xli_turn_off    " // li = LightIndicator
"                "
"                "

"Xli_turn_on     " // li = LightIndicator
"                " // Data has to define the led id (demo 0-5) and color.
"                " // Brightness will always be 100%.

"Xlock_open      "
"                "
"                "

"Xlock_close     "
"                "
"                "
```