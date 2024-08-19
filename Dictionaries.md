### Define Dictionary
* Each key is case sensetive
```
exampleDictionary = {
"key": "keys_equal_data"
}
```
* Each key must be unique
```
num_to_word = {
"1": "one",
"2": "two",
"3": "three",
"4": "four",
"5": "five",
"6": "six",
"7": "seven",
"8": "eight",
"9": "nine" 
}
```
# Read Data
## Method 1 : Read Like list
if we use like list, like this 
``` 
num_to_word("9")
# output : nine
``` 
if coming value doesnt match any dictionary key, like this
```
num_to_word("19")
# output : Program give it crash
```
program give it crash and stopped, how can we solve this critic problem...
## Method 2 : Get : return dictionary key data
2 tpye uses
1. Type use cases is doesnt take default argument
```
num_to_word.get("9")
# Program return 'nine' value and keep runing
num_to_word.get("10")
# Program return 'None' value and keep runing
```
2. Type use cases is take default argument
```
num_to_word.get("10", "Invalid number")
# Program return 'Invalid number' value and keep runing
```
# Write Data
Some cases we add new key in dictionaries
```
print(num_to_word.get("10"))
# Output : None

num_to_word["10"] = "ten"

print(num_to_word.get("10"))
# Output : ten
```