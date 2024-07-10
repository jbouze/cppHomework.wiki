```
Author: jbouze
Branch: fortune
Commit: f4f909e24b3217d36c67d275b5a6344367334686
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ✅ |
| Homework 1 | Print hello world | Build binary | ✅ |
|  |  | Output is correct | ✅ |
| Homework 2 | Fortune teller | Build binary | ❌ |

# Encountered errors

<details><summary><b>Homework 2 | Fortune teller | Build binary</b></summary>


**`Status code`** 1

**`stderr`**
```css
fortune_teller.cpp:10:12: error: ‘array’ has not been declared in ‘std’
   10 | using std::array;
      |            ^~~~~
fortune_teller.cpp: In function ‘std::string getEnding(std::string)’:
fortune_teller.cpp:62:5: error: ‘array’ was not declared in this scope
   62 |     array<string, 3UL> endings = {
      |     ^~~~~
fortune_teller.cpp:62:17: error: expected primary-expression before ‘,’ token
   62 |     array<string, 3UL> endings = {
      |                 ^
fortune_teller.cpp:62:24: error: ‘endings’ was not declared in this scope
   62 |     array<string, 3UL> endings = {
      |                        ^~~~~~~

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
