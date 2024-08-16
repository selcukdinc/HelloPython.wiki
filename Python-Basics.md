## Make Comments
single row use `#`
multiple row use triple quotes " ''' "
```
# single row comment
'''
Multiple row comment
1
2
3
'''
```
## Terminal Commands
* write : `print()`
* read : `input()` if add string bracket inside like this `input("Name : ")` looking console view like this <br>```Name : ```
* Format (Replace variables in strings) :  f'{var_name} [{var_name}] is a coder'
* If statements
```
if comdition1:
  ## if_code_block
elif comdition2:
  ## elif_code_block
else: 
```
## Loops
### While loop
```
while condition:
  ## while_code_block
```
#### Create basic trianlge with stars using while loops
```
i = 1
while i <= 5:
    print('* ' * i)
    i += 1
```
### for loop
```
for selected_name in name_lists:
  _for_code_block

for i in range(1, 12):
  print(f'hello {i}. world!')
```
### for loop in lists
```
fruits = ["apple", "banana", "grape", "melon", "strawberry"]
for fruit in fruits:
  print(f"i like {fruit}")

# output:
# i like apple
# i like banana
# i like grape
# i like melon
# i like strawberry
```
