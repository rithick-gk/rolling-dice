```python
import random 

while True: 
    choice = input('Roll the dice? (y/n): ').lower()
    if choice == 'y':
        die1 = random.randint(1,6)
        die2 = random.randint(1,6)
        print(f'{die1}, {die2})')
    elif choice == 'n':
        print('Thanks for playing!')
        break
    else:
        print('Invalid choice!')
        
```

    Roll the dice? (y/n):  y
    

    1, 1)
    

    Roll the dice? (y/n):  y
    

    5, 2)
    

    Roll the dice? (y/n):  y
    

    2, 3)
    

    Roll the dice? (y/n):  n
    

    Thanks for playing!
    


```python

```
