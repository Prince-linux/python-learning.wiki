# Conversion to Integer

Input | conversion |
------|------------|
int(4)| 4|
int(-3.11) | -3|
int("5") | 5|
int("-7") | -7|
int("5.68") | Traceback (most recent call last): File " <stdin> ", line 1, in <module> |
            | ValueError: invalid literal for int() with base 10: '5.8' |
int("five") | Traceback (most recent call last): File " <stdin> ", line 1, in <module> |
            | ValueError: invalid literal for int() with base 10: 'five' |
int(4j) | Traceback (most recent call last): File " <stdin> ", line 1, in <module> |
        | TypeError: can't convert complex to int |
int("4 + 9 - 1") | Traceback (most recent call last): File " <stdin> ", line 1, in <module> |
                 | ValueError: invalid literal for int() with base 10: '4 + 9 -1' |
int("5x") | Traceback (most recent call last): File " <stdin> ", line 1, in <module> |
          | ValueError: invalid literal for int() with base 10: '5x' |



 
