-> How to Run

Clone this repository:

git clone https://github.com/unaizanouman/GCD.git
cd GCD


Run the Python file:

python gcd.py

-> Explanation

The Euclidean Algorithm is used to compute the GCD.

It works by repeatedly replacing the larger number with the remainder of dividing the larger by the smaller until one number becomes zero.

The non-zero number at the end is the GCD.

-> Example:

GCD(48, 18)
→ 48 % 18 = 12
→ 18 % 12 = 6
→ 12 % 6 = 0
→ GCD = 6 

-> Features

- Very simple implementation

- Works for positive integers

- Efficient (fast even for large numbers)

-> Future Improvements:

Add support for multiple inputs (finding GCD of a list of numbers).

Extend to calculate LCM (Least Common Multiple) as well.
