# Python Basics Quiz: Variables, Operators, Math, Assignment, Compare

**20 questions · 4 options each · 1 mark per question**

---

## Section A: Variables

**Q1. Which of these is a valid variable name in Python?**
- A) `2data`
- B) `data-2`
- C) `data_2`
- D) `data 2`

**Q2. What is the output of `print(type(10.5))`?**
- A) `<class 'int'>`
- B) `<class 'float'>`
- C) `<class 'double'>`
- D) `<class 'str'>`

**Q3. In Python, `sales` and `Sales` are:**
- A) The same variable
- B) Different variables (Python is case-sensitive)
- C) An error
- D) Same only for numbers

**Q4. What is the output?**
```python
x = 5
x = "five"
print(type(x))
```
- A) `<class 'int'>`
- B) Error: cannot change type
- C) `<class 'str'>`
- D) `<class 'float'>`

---

## Section B: Math (Arithmetic Operators)

**Q5. What is the output of `print(7 / 2)`?**
- A) `3`
- B) `3.5`
- C) `4`
- D) `3.0`

**Q6. What is the output of `print(7 // 2)`?**
- A) `3.5`
- B) `4`
- C) `3`
- D) `1`

**Q7. What is the output of `print(17 % 5)`?**
- A) `2`
- B) `3`
- C) `3.4`
- D) `12`

**Q8. What is the output of `print(2 ** 3)`?**
- A) `6`
- B) `5`
- C) `9`
- D) `8`

**Q9. What is the output of `print(2 + 3 * 4)`?**
- A) `20`
- B) `14`
- C) `24`
- D) `9`

**Q10. What is the output of `print(-7 // 2)`?**
- A) `-3`
- B) `-3.5`
- C) `-4`
- D) `3`

---

## Section C: Assignment Operators

**Q11. What is the value of `x`?**
```python
x = 10
x += 5
```
- A) `15`
- B) `10`
- C) `5`
- D) `105`

**Q12. What is the value of `x`?**
```python
x = 20
x //= 3
```
- A) `6.66`
- B) `7`
- C) `2`
- D) `6`

**Q13. What is the value of `x`?**
```python
x = 3
x **= 2
```
- A) `6`
- B) `9`
- C) `5`
- D) `1`

**Q14. What is the output?**
```python
a, b = 10, 20
a, b = b, a
print(a, b)
```
- A) `10 20`
- B) `20 20`
- C) `20 10`
- D) Error

**Q15. What is the output?**
```python
x = 10
y = x
x = 50
print(y)
```
- A) `50`
- B) `10`
- C) `60`
- D) Error

---

## Section D: Comparison Operators

**Q16. Which operator checks if two values are equal?**
- A) `=`
- B) `===`
- C) `:=`
- D) `==`

**Q17. What is the output of `print(5 == 5.0)`?**
- A) `True`
- B) `False`
- C) Error
- D) `None`

**Q18. What is the output of `print(10 != 10)`?**
- A) `True`
- B) `False`
- C) `10`
- D) Error

**Q19. What is the output of `print("apple" < "banana")`?**
- A) `False`
- B) Error: cannot compare strings
- C) `True`
- D) `None`

**Q20. What is the output of `print(3 < 5 > 4)`?**
- A) `False`
- B) Error
- C) `None`
- D) `True`

---
---

## Answer Key

| Q | Ans | Explanation |
|---|-----|-------------|
| 1 | C | Names can't start with a digit or contain `-` or spaces |
| 2 | B | Decimal numbers are `float` |
| 3 | B | Python is case-sensitive |
| 4 | C | Python is dynamically typed, so a variable can change type |
| 5 | B | `/` always gives a float |
| 6 | C | `//` is floor division |
| 7 | A | `%` gives the remainder: 17 = 5×3 + **2** |
| 8 | D | `**` is power: 2³ = 8 |
| 9 | B | `*` runs before `+`: 2 + 12 = 14 |
| 10 | C | Floor rounds down (towards −∞): −3.5 → −4 |
| 11 | A | `x = x + 5` |
| 12 | D | 20 // 3 = 6 |
| 13 | B | 3² = 9 |
| 14 | C | Tuple swap |
| 15 | B | `y` kept the old value 10; changing `x` later doesn't affect `y` |
| 16 | D | `=` assigns, `==` compares |
| 17 | A | Equal values, even though one is int and one is float |
| 18 | B | 10 is equal to 10, so "not equal" is False |
| 19 | C | Strings compare letter by letter: 'a' comes before 'b' |
| 20 | D | Chained: `3 < 5 and 5 > 4` → True |
