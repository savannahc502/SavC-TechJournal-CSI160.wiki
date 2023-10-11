# Feedback Readings for Week 3: Functions Notes

## Functions 

Introduction to Functions Video (Watch up to 10:30): https://www.youtube.com/watch?v=9Os0o3wzS_I 

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/16815fae-24cb-4887-a0d8-46131c38d477)

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/bc9dbadc-6b4f-4c4c-b12a-cf6ced788cdd)

**How to Comment Functions**
* All functions must start with a docstring (triple double-quote marks) that includes a one sentence description (a paragraph if complicated), a list of arguments and the usage, the return value usage and type, assumptions and conditions, and errors (though class has not covered this yet). 

An example below from Canvas: 

```
def celsius_to_fahrenheit(temperature_in_celcius):
  """This function converts a number from Celcius to Fahrenheit
  
  Arguments:
        temperature_in_celcius (float): The temperature to convert

  Returns:
        float: The temperature in Fahrenheit

  Assumptions:
        Assumes that temperature_in_celcius is a float
  """
```

**Math Module**
* Python Documentation: https://docs.python.org/3/library/math.html

**Built in Functions**
* Python Documentation: https://docs.python.org/3/library/functions.html

## Binary & Hexadecimal Numbers: 

<html><body>
<!--StartFragment--><div dir="ltr" style="margin-left:5pt;" align="left" id="docs-internal-guid-8eb0126b-7fff-a4ea-bd47-750947bfba6b">

Base 10 | Decimal | Digits 0-9
-- | -- | --
Base 2 | Binary | Digits 0-1
Base 8 | Octal | Digits 0-7
Base 16 | Hexadecimal | Digits 0-9, A-F

</div><!--EndFragment-->
</body>
</html>


When using the decimal system, this means each digit to the right will be 10 times the value of the position to the right. Knowing the base of a number system is essential in reading that number system. For example, 91 means: 9 values of 10 (9x10) plus 1 value of 1. 1 represents itself, but the digit 9 represents 10^1. 

This method can be used to evaluate any number system. For example, in the binary system the base is 2 and we have the digits 0-1 to use. The value of 101010 in binary broken down into decimal is: 
(1x0)+(2x1)+(4x0)+(8x1)+(16x0)+(32x1) = 42 decimal (when reading right to left)
Remember, the rightmost digit base’s exponent is 0, which means you multiply by one. 

<html><body>
<!--StartFragment--><p dir="ltr" style="line-height:2.4;text-indent: 36pt;margin-top:0pt;margin-bottom:0pt;" id="docs-internal-guid-45acad0a-7fff-9291-35a0-71cf38d7b1ae"><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Similar to the decimal system,</span><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:700;font-style:italic;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> hexadecimal notation</span><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> uses digits 0-9. However, it also uses the letters A-F for larger values than 9. This can look like:&nbsp;</span></p><div dir="ltr" style="margin-left:5pt;" align="left">

Hexadecimal Value | Decimal Value | Binary Value
-- | -- | --
1 | 1 | 0001
A | 10 | 1010
B | 11 | 1011
C | 12 | 1100
D | 13 | 1101
E | 14 | 1110
F | 15 | 1111

</div><!--EndFragment-->
</body>
</html>

* `0x is the prefix for hexadecimal numbers, and 0b is the prefix for binary numbers.`
* Hexadecimal digits all have their own corresponding four-digit binary code. You can use this to easily convert between the two.

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/5e79e380-88e5-4f7b-968a-e7b9774f61f2)
* Image from Khan Academy 

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/aedbc7d5-4735-46cf-937f-906930b0b064)
* Image from Khan Academy 

Videos: 
* Binary System: https://www.youtube.com/watch?v=ku4KOFQ-bB4
* Adding Binary Numbers: https://www.youtube.com/watch?v=RgklPQ8rbkg
* Hexadecimal System: https://www.youtube.com/watch?v=4EJay-6Bioo 
* Converting between Binary and Hexadecimal: https://www.youtube.com/watch?v=8T4F7WboWPQ 
* Floating Point Numbers: https://www.youtube.com/watch?v=PZRI1IfStY0


**For now, skipping negative binary numbers: revisit later in time**
* https://www.youtube.com/watch?v=lKTsv6iVxV4 

Negative binary numbers use two's complement. The explanation below was copied from my Canvas Classroom and is not my original work: 

"The idea behind two’s complement is this: It would be very convenient if the representation of a number plus the representation of its negation added up to 0. For example, since 3 added to -3 is 0, it would be nice if the binary representation of 3 plus the binary representation of -3 added up to 0. We already know what the binary representation of 3 is 11. Let’s imagine that we have an 8-bit computer (rather than 32- or 64-bit), just to make this example easier. Then, including the leading 0’s, 3 would be represented as 00000011. Now, how could we represent -3 so that its representation added to 00000011 would be 0, that is 00000000?

Notice that if we “flip” all of the bits in the representation of 3, we get 11111100. Moreover, 00000011 + 11111100 = 11111111. If we add one more to this we get 11111111 + 00000001 and when we do the addition with carries we get 100000000; a 1 followed by eight 0’s. If the computer is only using eight bits to represent each number then that leftmost ninth bit will not be recorded! So, what will be saved is just the lower eight bits, 00000000, which is 0. So, to represent -3, we can simply take the representation of 3, flip the bits, and then add 1 to that. (Try it out to make sure that you see how this works.) In general, the representation of a negative number in the two’s complement system involves flipping the bits of the positive number and then adding 1." 

**Floating Points**

Python Documentation: https://docs.python.org/3/tutorial/floatingpoint.html 