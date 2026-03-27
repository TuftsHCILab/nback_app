# Nback App

Run using command 

```python3 pygame_nback.py```

The default experimental block number is 9, but the number of experimental blocks can be set with the --blocks flag:

```python3 pygame_nback.py --blocks 3```

<em>Note: If the number given isn't divisible by the 3 levels (0, 1, 2), the number of experimental blocks will reduce to the lowest divisible number. (i.e. --blocks 5 will set 3 experimental blocks, 10 will set 9, and so on)</em>

Debug mode can also be toggled with the --debug flag. This reduces the rest time during fixation and decreases the number of trials per experimental block. The default for this flag is False

```python3 pygame_nback.py --debug True```