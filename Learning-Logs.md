# Page: input

## Date: 15 Nov
The robot asks a questions and waits. Whatever I type comes back as words, even if I type in numbers.
## example:
age = int(input("How old are you? "))
## My mistake:
My mistake was that I wrote age + 1 and typed 22, I thought it would show up as 23, but I it showed an error message instead, what I did wrong was I didn't use int to translate from words to numbers. So input gave me the word “22”. int(...) fixed it.