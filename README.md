# Huffman-Shannon_fano
# Aim:
Consider a discrete memoryless source with symbols and statistics {0.45,0.35.0.2} for its output. 
Apply the Huffman and Shannon-Fano to this source. 
Show that by drawing the tree diagram, and 
Calculate the average code word length, entropy, variance, redundancy, and efficiency.
# Tools Required:
Google Collab
# Program:
```
import math
# Probabilities given
p = [0.45,0.35,0.2]
# Corresponding Huffman/Shannon-Fano code lengths
lk = [1,2,2]
n = len(p)
# Average Codeword Length
L = sum(p[k] * lk[k]
for k in range(n))
# Entropy
hs = sum(p[k] * math.log(1 / p[k], 2)
 for k in range(n))
hs = round(hs, 3)
# Efficiency & Redundancy
eff = round(hs / L, 3)
red = round(1 - eff, 3)
# Variance of codeword length
var = sum(p[k] * (lk[k] - L) ** 2
for k in range(n))
var = round(var, 3)
print(f"Average Codeword Length is : {L}")
print(f"Entropy is : {hs}")
print(f"Efficiency is : {eff * 100}%")
print(f"Redundancy is : {red}")
print(f"Variance is : {var}")
```
# Calculation:
<img width="720" height="1040" alt="image" src="https://github.com/user-attachments/assets/3a2faff7-ed3e-4957-857f-de7f5ff45592" />

# Output
<img width="1011" height="215" alt="image" src="https://github.com/user-attachments/assets/264ef478-7f16-4c9b-8883-e72c0ae4aff7" />

# Results:
The Hamming-Shannon fano statistics of statistics {0.45,0.35.0.2} is verified.

