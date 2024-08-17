### Define List
```
numbers = [1, 2, 3, 4, 5]
```
## Add it
### Append : Add new number at end of the list
```
# .append(_number)
numbers.append(6)
# numbers = [1, 2, 3, 4, 5, 6]
```
### Insert : Add new number any where in the list
```
# .insert(_index, _number)
numbers.insert(0, 7) 
# numbers = [7, 1, 2, 3, 4, 5, 6]
```
## Sort it
### Sort : Sorts the list form smallest to largest
```
# .sort()
numbers.sort()
# numbers = [1, 2, 3, 4, 5, 6, 7]
```
### Reverse : Flips the list
```
# .reverse()
numbers.reverse()
# numbers = [7, 6, 5, 4, 3, 2, 1]
```
## Remove - Clear
### Pop : Remove number at the end of the list
```
# .pop()
numbers.pop()
# numbers = [7, 6, 5, 4, 3, 2]
```
### Remove : Removes the desired number from the list
```
# .remove(_number)
numbers.remove(7)
# numbers = [6, 5, 4, 3, 2]
```
### Clear : Clear all the list numbers
```
# .clear()
numbers.clear()
# numbers = []
```
## Count, Copy
### Count : Returns how many of the same numbers
```
numbersTemp = [1, 2, 1, 3, 3, 4, 2, 1, 1, 1]
# .count(_number)
print(numbersTemp.count(1))
# Output : 5
```
### Copy : Copy the list different variable
```
# .copy()
list1 = [1, 2, 3]
list2 = list1.copy()
list1.append(4)
# list1 = [1, 2, 3, 4]
# list2 = [1, 2, 3]
```