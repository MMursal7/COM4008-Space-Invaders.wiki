Page: input

Date: 15 Nov

The robot asks a question and waits. Whatever I type comes back as words, even if I type in numbers.

Example: age = int(input("How old are you? "))

My mistake: I wrote age + 1 and typed 22. I thought it would show 23, but it showed an error message instead. What I did wrong was not using int to translate from words to numbers. input gave me the word "22". int(...) fixed it.