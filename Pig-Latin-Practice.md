This is a starter code, you can copy it into an interpreter and attempt to get it to work. The goal is for it to convert piglatin into English. 

```
# Name:
# Large Project: Pig Latin
# piglatin.py

"""
Google -> ooglegay
frog -> rogfay
ate -> ateway

Have a nice day
avehay away icenay ayday
"""

vowels = ('a', 'e', 'i', 'o', 'u')




def convert_word(word):
    """Converts an individual word to piglatin
    
    :param word (String) The word to convert
    
    :return (String) the word in piglatin
    
    Helper function that converts one word into Pig-Latin. Remember, our word is
    the function's argument, like 4 is the argument in sqrt(4). We don't need to
    know anything about the sentence from which the word came.
    
    Also, remember that strings are index-able, just like lists and tuples. But,
    they are immutable, like tuples. So when we want to append "ay" or "hay" to
    the end, we can't use append(). But, we can use the string concatenation (+)
    operator to return a new string.
    
    e.g. we can't do "a".append("b"), but we can do "a" + "b".
    For error handling purposes, you should convert each word to lowercase using word.lower()
    """
    
    wordInPigLatin = ""
    ####### YOUR CODE HERE ######

    ####### YOUR CODE HERE ######
    return wordInPigLatin


def convert_sentence(sentence):
    """Convert a sentence to piglatin
    
    Makes use of convert_word() to convert the sentence.
    
    :param sentence (String) The sentence to convert
    
    :return (String) The sentence in piglatin
    """
    new_sentence = ""
    ####### YOUR CODE HERE ######

    ####### YOUR CODE HERE ######
    return new_sentence

# The main program

print('Type in your sentence to be converted to Pig-Latin!')
print("Please don't use punctuation or numbers.")

text = input()  
                  
print
print(convert_sentence(text))
```