# First Semester C Programs

C programs from my first semester of BSc CSIT at Deerwalk Institute of Technology, covering classwork, homework and practice. They run from printing a first message to functions, binary search and writing to files.

## Running a program

You need a C compiler such as `gcc` or `clang`.

```bash
git clone https://github.com/AryanThapa7/first-sem.git
cd first-sem
gcc searching/binary_search.c -o binary_search
./binary_search
```

## Programs

### [basics](basics)

| Program | What it does |
| --- | --- |
| [welcome_message.c](basics/welcome_message.c) | Prints a welcome message |
| [print_integer.c](basics/print_integer.c) | Reads an integer and prints it |
| [arithmetic_operations.c](basics/arithmetic_operations.c) | Sum, difference, product and quotient of two numbers |
| [two_decimal_places.c](basics/two_decimal_places.c) | Prints a number to two decimal places |
| [ascii_value.c](basics/ascii_value.c) | Prints the ASCII value of a character |
| [student_details.c](basics/student_details.c) | Reads a name and roll number |
| [check_scanf_input.c](basics/check_scanf_input.c) | Uses the return value of `scanf` to check the input |
| [rectangle_area_perimeter.c](basics/rectangle_area_perimeter.c) | Area and perimeter of a rectangle |
| [celsius_to_fahrenheit.c](basics/celsius_to_fahrenheit.c) | Converts Celsius to Fahrenheit |
| [marks_percentage.c](basics/marks_percentage.c) | Total and percentage of five subjects, rejecting marks outside 0 to 100 |
| [swap_numbers.c](basics/swap_numbers.c) | Swaps two numbers with a temporary variable |

### [conditionals](conditionals)

| Program | What it does |
| --- | --- |
| [vowel_or_consonant.c](conditionals/vowel_or_consonant.c) | Checks whether a letter is a vowel |
| [calculator_switch.c](conditionals/calculator_switch.c) | Four-operation calculator using `switch` |

### [loops](loops)

| Program | What it does |
| --- | --- |
| [sum_1_to_10.c](loops/sum_1_to_10.c) | Adds the numbers 1 to 10 |
| [sum_1_to_10_commented.c](loops/sum_1_to_10_commented.c) | The same program with each step explained |
| [read_until_zero.c](loops/read_until_zero.c) | Keeps reading numbers until 0 is entered |
| [read_until_n.c](loops/read_until_n.c) | Keeps reading characters until `n` is entered |
| [repeat_addition.c](loops/repeat_addition.c) | Adds pairs of numbers until the user stops |
| [canteen_menu.c](loops/canteen_menu.c) | Canteen ordering menu with `do while` and `switch` |
| [guess_the_number.c](loops/guess_the_number.c) | Number guessing game with "too high" and "too low" hints |
| [power.c](loops/power.c) | Raises a number to a power |
| [geometric_series.c](loops/geometric_series.c) | Prints the terms of a geometric series |
| [lcm.c](loops/lcm.c) | Lowest common multiple of two numbers |
| [star_triangle.c](loops/star_triangle.c) | Prints a triangle of stars |
| [star_triangle_inverted.c](loops/star_triangle_inverted.c) | Prints the triangle upside down |

### [number-programs](number-programs)

| Program | What it does |
| --- | --- |
| [armstrong_number.c](number-programs/armstrong_number.c) | Checks for a three-digit Armstrong number |
| [armstrong_number_alt.c](number-programs/armstrong_number_alt.c) | A second version of the same check |
| [perfect_number.c](number-programs/perfect_number.c) | Checks whether a number equals the sum of its divisors |
| [perfect_square.c](number-programs/perfect_square.c) | Checks for a perfect square |
| [reverse_number.c](number-programs/reverse_number.c) | Reverses the digits of a number |
| [average_of_digits.c](number-programs/average_of_digits.c) | Averages the digits of a number |

### [functions](functions)

| Program | What it does |
| --- | --- |
| [sum_function.c](functions/sum_function.c) | Adds two numbers inside a function |
| [calculator.c](functions/calculator.c) | Calculator with one function per operation |

### [searching](searching)

| Program | What it does |
| --- | --- |
| [binary_search.c](searching/binary_search.c) | Binary search on a sorted array |

### [file-handling](file-handling)

| Program | What it does |
| --- | --- |
| [write_text_file.c](file-handling/write_text_file.c) | Writes text to a file one character at a time, with notes on file modes |
