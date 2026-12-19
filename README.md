Part 1: Lists
Task	Description	Method / Concept Used
1a.	Create age_list with 5 integers	List literal [...]
1b.	Create name_list with 5 strings	List literal [...]
2a.	Append "Yazhini" to name_list	append()
2b.	Insert 30 at index 2 in age_list	insert(index, value)
2c.	Remove "Yazhini" from name_list	remove()
2d.	Pop the last element of age_list	pop()
2e.	Extend age_list with [29, 30, 26]	extend()
2f.	Sort age_list in descending order	sort(reverse=True)
2g.	Find max, min and sum of ages	max(), min(), sum()
3a.	First element of name_list	Index [0]
3b.	Last element of name_list	Negative index [-1]
3c.	Elements from index 2 to 4	Slicing [2:5]
3d.	Elements in reverse order	Slicing [::-1]

Key points

append() adds a single item, while extend() adds every item from another list.
Slicing [2:5] includes index 2 but excludes index 5.
Part 2: Dictionary
Task	Description	Method / Concept Used
a.	Create student_marks with 5 students (marks 0 to 100)	Dictionary literal {key: value}
b.	Print the mark of a specific student	student_marks["name"]
c.	Add "Janani" with a mark of 80	Assignment to a new key
d.	Update an existing student's mark to 82	Assignment to an existing key
e.	Print all keys, values and key-value pairs	keys(), values(), items()

Key points

Keys are unique. Assigning to an existing key replaces its value.
items() returns (key, value) pairs as tuples.
Part 3: Sets
Task	Description	Method / Concept Used
a	Create my_set from ['a','e','i','o','u','a','a','i']	set()
b	Try my_set[4] = 's'	Raises TypeError
c	Create set1 and set2	Set literal {...}
d	Union and intersection of set1 and set2	| / union(), & / intersection()

Explanation for 3a A set stores only unique elements, so the duplicates 'a' and 'i' are kept once. Sets are unordered, so the printed order can vary. The result contains 5 elements: a, e, i, o, u.

Explanation for 3b Sets are unordered and have no index positions, so item assignment such as my_set[4] = 's' is not supported. Python raises TypeError: 'set' object does not support item assignment. Use add() to insert a new element.

Expected output for 3d

Union: {1, 2, 3, 5, 7, 8, 9, 10}
Intersection: {3, 5}
Part 4: Performance Category Program

The program prompts for a score from 0 to 10 (inclusive) and prints the performance category.

Score	Category
Greater than 7	Above Average
4 to 7 (inclusive)	Average
Less than 4	Below Average

Scores outside 0 to 10 print an "Invalid score" message.

Sample run

Enter your score (0 to 10): 7
Average: Good effort! Keep practicing.

Boundary values tested: 0, 3, 4, 7, 8, 10, 11 (invalid)
