# Feedback Readings for Week 3: Functions Notes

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

* Some computer languages use 0x or 0X to represent base 16 hexadecimal numbers, and letters can be uppercase or lowercase. 
* Hexadecimal digits all have their own corresponding four-digit binary code. You can use this to easily convert between the two.

![image](https://github.com/savannahc502/SavC-TechJournal-CSI160/assets/113316987/940577ea-146e-47f7-937a-867178b9d3ae)

Videos: 
* Binary System: https://www.youtube.com/watch?v=ku4KOFQ-bB4
* Adding Binary Numbers: https://www.youtube.com/watch?v=RgklPQ8rbkg
