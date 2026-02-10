# CSCI124-CH07-EXERCISES
Programming Exercises From C++ Programming: From Problem Analysis to Program Design by DS Malik
## CH07PE02 Instructions  
Redo _Programming Exercise 16_ of _Chapter 4_ so that all the named constants are defined in a `namespace royaltyRates`. 

Instructions for *Programming Exercise 16* of *Chapter 4* have been posted below for your convenience. 

A new author is in the process of negotiating a contract for a new romance novel. The publisher is offering three options. In the first option, the author is paid $5,000 upon delivery of the final manuscript and $20,000 when the novel is published. In the second option, the author is paid 12.5% of the net price of the novel for each copy of the novel sold. In the third option, the author is paid 10% of the net price for the first 4,000 copies sold, and 14% of the net price for the copies sold over 4,000. The author has some idea about the number of copies that will be sold and would like to have an estimate of the royalties generated under each option. Write a program that prompts the author to enter the net price of each copy of the novel and the estimated number of copies that will be sold. The program then outputs the royalties under each option and the best option the author could choose. (Use appropriate named constants to store the special values such as royalty rates and fixed royalties.)

>Output should include "Royalty option1: , Royalty option2: , Royalty option3: " with their respective values from the program.  

**Hint:  Don't feel like you have to start from scratch.  Copy CH04PE16 from your Chapter 4 lab assignment and modify the work you have already completed.**  
*Note:  Yes these are the same tests from CH04PE16, but your instructor will be checking to make sure you've made the requested modifications*  
### CH07PE02 Test 1    
**Input:**  
25000  
10        
**Output:**  
Option 3 is the best and the royalty is: 33400.00  
Royalty option 1: 25000.00  
Royalty option 2: 31250.00  
Royalty option 3: 33400.00  
### CH07PE02 Test 2    
**Input:**  
4100  
50      
**Output:**  
Option 2 is the best and the royalty is: 25625.00  
Royalty option 1: 25000.00  
Royalty option 2: 25625.00  
Royalty option 3: 20700.00  
### CH07PE02 Test 3    
**Input:**  
4000  
50      
**Output:**  
Options 1 and 2 are the same and give the best royalty, which is: 25000.00  
Royalty option 1: 25000.00  
Royalty option 2: 25000.00  
Royalty option 3: 20000.00  
### CH07PE02 Test 4    
**Input:**  
500  
10    
**Output:**  
Option 1 is the best and the royalty is: 25000.00  
Royalty option 1: 25000.00  
Royalty option 2: 625.00  
Royalty option 3: 500.00  

## CH07PE04 Instructions  
Write a program that prompts the user to input a string. The program then uses the function `substr` to remove all the vowels from the string. For example, if `str = "There"`, then after removing all the vowels, `str = "Thr"`. 

After removing all the vowels, output the string. 

Your program must contain a function to remove all the vowels and a function to determine whether a character is a vowel.  
**Note:  For this exercise, consider the vowels to be A, E, I, O and U**

### CH07PE04 Test 1  
**Input:**  
nouveau  
**Output:**  
After removing vowels: nv  

### CH07PE04 Test 2  
**Input:**  
AmOeBa  
**Output:**  
After removing vowels: mB  

### CH07PE04 Test 3  
**Input:**  
supercalifragilisticexpialidocious  
**Output:**  
After removing vowels: sprclfrglstcxpldcs  
## CH07PE08 Instructions
Write a program that reads in a line consisting of a student’s name, Social Security number, user ID, and password. The program outputs the string in which all the digits of the Social Security number and all the characters in the password are replaced by `x`. (The Social Security number is in the form `000-00-0000`, and the user ID and the password do not contain any spaces. Remove the dashes from the Social Security number in your program output.) 
 
Your program should not use the operator `[]` to access a string element. Use the appropriate functions described in _Table 7-1_ below. 

Expression | Effect
---|---|
strVar.at(index)|Returns the element at the position specified by **index**|
strVar[index]|Returns the element at the position specified by **index**|
strVar.append(n, ch)|Appends **n** copies of **ch** to **strVar**, where **ch** is a **char** variable or a **char** constant|
strVar.append(str)|Appends **str** to **strVar**|
strVar.clear()|Deletes all the characters in **strVar**
strVar.compare(str)|Returns **1** if **strVar** > **str** returns **0** if **strVar** == **str**; returns **−1** if **strVar** < **str**|
strVar.empty()|Returns **true** if **strVar** is empty; otherwise it returns **false**|
strVar.erase()|Deletes all the characters in **strVar**|
strVar.erase(pos, n)|Deletes **n** characters from **strVar** starting at position **pos**|
strVar.find(str)|Returns the index of the first occurrence of **str** in **strVar**. If **str** is not found, the special value **string::npos** is returned|
strVar.find(str, pos)|Returns the index of the first occurrence at or after **pos** where **str** is found in **strVar**|
strVar.find_first_of(str, pos)|Returns the index of the first occurrence of any character of **strVar** in **str**. The search starts at **pos**|
strVar.find_first_not_of(str, pos)|Returns the index of the first occurrence of any character of **str** not in **strVar**. The search starts at **pos**|
strVar.insert(pos, n, ch)|Inserts **n** occurrences of the character **ch** at index **pos** into **strVar**; **pos** and **n** are of type **string::size_type**; and **ch** is a character|
strVar.insert(pos, str)|Inserts all the characters of **str** at index **pos** into **strVar**|
strVar.length()|Returns a value of type **string::size_type** giving the number of characters in **strVar**|
strVar.replace(pos, n, str)|Starting at index **pos**, replaces the next **n** characters of **strVar** with all the characters of **str**. If **n** >  **length** of **strVar**, then all the characters until the end of **strVar** are replaced |
strVar.substr(pos, len)|Returns a **string** which is a substring of **strVar** starting at **pos**. The length of the substring is at most **len** characters. If **len** is too large, it means “to the end“ of the string in **strVar*|
strVar.size()|Returns a value of type **string::size_type** giving the number of characters in **strVar**
strVar.swap(str1)|Swaps the contents of **strVar** and **str1**. **str1** is a **string** variable|  

### CH07PE08 Test 1  
**Input:**  
Snoopy 135792468 TheRedBaron00 dogHouse45    
**Output:**  
Snoopy xxxxxxxxx TheRedBaron00 xxxxxxxxxxxx     

### CH07PE08 Test 2  
**Input:**  
Ramona Quimby 123456789 RQuimby82 password123    
**Output:**  
Ramona Quimby xxxxxxxxx RQuimby82 xxxxxxxxxxx  

### CH07PE08 Test 3  
**Input:**  
Anne Shirley Blythe 194637784 GreenGablesGirl secretCode123    
**Output:**  
Anne Shirley Blythe xxxxxxxxx GreenGablesGirl xxxxxxxxxxxxxx   

## CH07PE10 Instructions  
**This code has been started for you and the code does currently run.  Complete the missing portions!**
An oil slick occurs when an underwater refinery pipe ruptures, pumping oil into the water. The spilled oil sits on top of the water and causes a natural disaster. For simplicity, suppose that the oil sits on top of the water in the form of a circle. 
  
Write a program that prompts the user to enter the rate at which the ruptured pipe pumps oil (in gallons) per minute, the thickness of the oil on top of the water, and the number of days for which the area is covered by the spilled oil. The program outputs the spilled area (in kilometers) and the volume of oil (in gallons) on top of the water after each day.

> Format your output with `setprecision(8)` to ensure the proper number of decimals for testing!
**Since the headers for the tables are given to you, the auto grader will not be specifically checking for them.**  
**Don't feel like you have to remove or modify the headers, the grader will just skip them.**  
### CH07PE10 Test 1  
**Input:**  
5  
1  
3   
**Output:**   
```
1       0.00272550             7200.00  
2       0.00545099            14400.00  
3       0.00817649            21600.00  
```
### CH07PE10 Test 2  
**Input:**  
10  
5  
5  
**Output:**   
```
1       0.00327059            86400.00  
2       0.00654119           172800.00  
3       0.00981178           259200.00  
4       0.01308238           345600.00  
5       0.01635297           432000.00  
```
### CH07PE10 Test 3  
**Input:**  
17000    
10  
7  
**Output:**   
```
1       0.92666837         24480000.00  
2       1.85333674         48960000.00  
3       2.78000510         73440000.00  
4       3.70667347         97920000.00  
5       4.63334184        122400000.00  
6       5.56001021        146880000.00  
7       6.48667858        171360000.00  
```