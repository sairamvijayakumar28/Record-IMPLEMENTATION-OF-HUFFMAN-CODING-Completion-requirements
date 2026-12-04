# Huffman-Coding
## Name:Sairam V
## Reg No:212225230237
## Aim

To implement Huffman coding to compress the data using Python.

## Software Required

1. Anaconda - Python 3.7

## Algorithm:

### Step1:

Get the input string.

### Step2:

Calculate the frequency of occurrence of each character.

### Step3:

Create Huffman tree nodes and insert them into a priority queue.

### Step4:

Build the Huffman tree by repeatedly combining the two nodes with the smallest frequencies.

### Step5:

Generate Huffman codes by traversing the tree and display the results.

## Program:

### Step 1: Get the Input String

```python
# Step 1: Get the input String

import heapq
from collections import Counter

text = input("Enter the string: ")

print("Input String:", text)

```

**Output:**
<img width="713" height="87" alt="image" src="https://github.com/user-attachments/assets/6ff3c5b7-5bfa-4248-83f5-102dc2457bde" />


### Step 2: Calculate Frequency of Occurrence

```python
# Step 2: Calculate frequency of occurrence

frequency = Counter(text)

print("Character Frequencies:")
for char, freq in frequency.items():
    display_char = "SPACE" if char == " " else char
    print(display_char, ":", freq)
```

**Output:**

<img width="710" height="190" alt="image" src="https://github.com/user-attachments/assets/3eae4893-7359-45b3-b89f-9bf82b960132" />


### Step 3: Create Tree Nodes

```python
# Step 3: Create tree nodes

class Node:
    def __init__(self, char=None, freq=0):
        self.char = char
        self.freq = freq
        self.left = None
        self.right = None

    def __lt__(self, other):
        return self.freq < other.freq


heap = []

for char, freq in frequency.items():
    heapq.heappush(heap, Node(char, freq))

print("Number of tree nodes created:", len(heap))
```

**Output:**
<img width="710" height="100" alt="image" src="https://github.com/user-attachments/assets/31220a57-dc7f-4ae1-8050-b4666a3edb24" />

### Step 4: Build the Huffman Tree

```python
# Step 4: Main function to build Huffman tree

if len(heap) == 0:
    root = None

elif len(heap) == 1:
    root = heap[0]

else:
    while len(heap) > 1:

        left = heapq.heappop(heap)
        right = heapq.heappop(heap)

        merged = Node(freq=left.freq + right.freq)

        merged.left = left
        merged.right = right

        heapq.heappush(heap, merged)

    root = heap[0]

print("Huffman Tree Created Successfully")
```

**Output:**

<img width="717" height="105" alt="image" src="https://github.com/user-attachments/assets/dc9adab5-0168-42d9-81a0-4d04e46900a1" />


### Step 5: Generate and Print Huffman Codes

```python
# Step 5: Generate Huffman codes

codes = {}

def generate_codes(node, code=""):

    if node is None:
        return

    if node.char is not None:
        if code == "":
            code = "0"

        codes[node.char] = code
        return

    generate_codes(node.left, code + "0")
    generate_codes(node.right, code + "1")


generate_codes(root)

print("Huffman Codes Generated")
```

**Output:**

<img width="689" height="190" alt="image" src="https://github.com/user-attachments/assets/e79cd195-9988-4ce2-90ac-8d4447e0b77d" />

### Step 6: Print Characters and Huffman Codes

```python
# Step 6: Print the characters and its Huffman code

print("\nCharacter\tFrequency\tHuffman Code")
print("----------------------------------------")

for char, huffman_code in sorted(codes.items()):

    display_char = "SPACE" if char == " " else char

    print(
        f"{display_char}\t\t"
        f"{frequency[char]}\t\t"
        f"{huffman_code}"
    )
```

**Output:**

<img width="711" height="232" alt="image" src="https://github.com/user-attachments/assets/cd476b68-89ff-4e8e-b01c-d2553d4cb94e" />

### Step 7: Encode the Input String

```python
# Step 7: Encode the original string

encoded_string = "".join(codes[ch] for ch in text)

print("Original String :", text)
print("Encoded String  :", encoded_string)
```

**Output:**

<img width="698" height="186" alt="image" src="https://github.com/user-attachments/assets/94f99bea-5906-41ca-bf8e-ba35d0ad0b3e" />

### Step 8: Calculate Compression

```python
# Step 8: Calculate original and compressed bits

original_bits = len(text) * 8
compressed_bits = len(encoded_string)

print("Original Bits   :", original_bits)
print("Compressed Bits :", compressed_bits)

if original_bits > 0:
    compression_percentage = (
        (original_bits - compressed_bits) / original_bits
    ) * 100

    print(
        "Compression Percentage:",
        round(compression_percentage, 2),
        "%"
    )
```

**Output:**

<img width="727" height="150" alt="image" src="https://github.com/user-attachments/assets/d50e9366-7f07-4ecd-889c-d0d60d197d4a" />

## Result :
Thus the huffman coding was implemented to compress the data using python programming.
