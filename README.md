# Python Slot Machine Game 🎰

A fun **command-line Slot Machine** written in Python.
Deposit money, choose your bets, spin the reels, and see if luck is on your side!

---

##  Features

 Deposit custom amounts to start playing
 Bet on **1 to 3 lines**
 Adjustable bet amounts (Min: \$0, Max: \$100 per line)
 Randomized slot spins with weighted symbol probabilities
 Automatic winnings calculation
 Displays winning lines and balance updates in real time

---

## How to Play 🎮

1. **Deposit Money** 💰
   Start by entering the amount you want to play with.

2. **Choose Number of Lines** ➡️
   You can bet on **1, 2, or 3 lines**.

3. **Set Your Bet Amount** 🎯
   Choose how much to bet **per line** (within allowed range).

4. **Spin the Slots** 🎡
   The slot machine will randomly generate symbols.

5. **Check Your Winnings** 🏆
   Matching symbols across a line you bet on earn you winnings.

---

## Rules 📜

| Symbol | Frequency 🎲 | Value 💵 |
| ------ | ------------ | -------- |
| 🅰 (A) | 2            | \$5      |
| 🅱 (B) | 4            | \$4      |
| 🅲 (C) | 6            | \$3      |
| 🅳 (D) | 8            | \$2      |

* **Winning Condition:** All symbols in a bet line must match.
* **Winnings Formula:**
  `symbol value × bet amount`

---

## Installation & Run 🚀

Make sure you have **Python 3** installed.

```bash
# Clone the repository
git clone https://github.com/your-username/slot-machine-game.git

# Go to project folder
cd slot-machine-game

# Run the game
python main.py
```

---

## Example Gameplay 🖥

```
What would you like to deposit? $50
Enter the number of lines to bet on (1-3)? 3
What would you like to bet on each line? $5
You are betting $5 on 3 lines.
Total bet is equal to: $15

A | B | D
D | D | D
C | A | B

You won $10.
You won on lines: 2
Current balance is $45
```

---

## Future Improvements 🔮

*  Add colors for a better CLI experience
*  Implement jackpots or bonus rounds
*  Save game progress between runs
*  Allow custom symbol values and probabilities
*  Implement UPI system to add/withdraw tokens

---

## 📄 License

This project is licensed under the **MIT License**.
You’re free to modify and share it as you like.

---
