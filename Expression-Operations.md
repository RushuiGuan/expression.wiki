* Operation and variable names are case insensitive
* string literals are enclosed by double quotes.  use backspace(\\) as escape for the following: \\\\, \t(tab), \n(newline), \"(double quote)
* Prefix operations (functions) and variables names should be words (^[A-Za-z_]+$)
* For most operations, if an operand is null, the function will evaluate as null just like SQL.  There are some exceptions
    - not(a) will return true if a is null
* Boolean evaluation: just like a scripting language, null, false(Boolean) and 0 (number) will be evaluated as false and everything else will be evaluated as true.
    - if(3 and "xyz", "a", "b") is legal and will return "a"
    - if(2 - 2, "a", "b") will return "b"
* function(x, y, [z]): [] means z is an optional operand.
* Arithmetic Operations: +, -, *, /, %(mod), power, +(positive), -(negative)
    - 1 + 4 / (2-9) + 1%2 + power(2, 8)
    - 1 - -1 
* Logical Operations: if, >, >=, <, <=, =, <>(not equal), not, and, or
    - if(condition, result_if_true, [result_if_false])  
    _when result_if_false is omitted, the statement will return null of condition is false._
    - if(a>2 and b>4 or c<1, a + b, b + c)
    - if(a = b or b <> c or not(x), a)
* Date functions
    - Today(), Now()
    - Today() + 1
    _Add one day to today and return another datetime object_
    - MonthName(date): Return the long month name
    - ShortMonthName(date): Return the short month name
    - Year(date): return the year of the date value
    - Month(date): return the month of the date value
* String functions
    - Format(value, format): Format a value using C# format string
    - text(value): Convert a value to text
    - PadLeft(value, count, [padding_char]): Convert the value to text and pad the left side with the specified character.  If padding_char is omitted, space will be used.
    - PadRight(value, count, [padding_char]): Same as above except padding right.
    - IsBlank(value): Return true if the value is null, empty string or string with white spaces.
* Others
    - Coalesce(a, [b], [c], [d] ...): return the first non null value
    - Min(a, b, [c], [d], ...): return the min value.  Supports numeric, datetime or string, single type only.
    - Max(a, b, [c], [d], ...): return the max value.  Same as above
    - CurrentUser(): return the current windows user