# Huffman-Coding
## Aim
To implement Huffman coding to compress the data using Python.

## Software Required
1. Anaconda - Python 3.7

## Algorithm:
### Step1:
<br>Get the input string and initialize the Huffman coding function.
Example input: "huffman coding".


### Step2:
<br>Calculate the frequency of each character in the input string using a dictionary.

### Step3:
<br>Create tree nodes where each node contains a character and its frequency.

### Step4:
<br>Build the Huffman Tree by repeatedly:

Sorting nodes by frequency
Selecting the two nodes with the smallest frequencies
Merging them into a new node with combined frequency.

### Step5:
<br>Generate Huffman codes by traversing the Huffman Tree:

Assign 0 for the left branch
Assign 1 for the right branch
Then print each character with its generated Huffman code.

 
## Program:

``` Python

# Step 1: Get the input string
input_string = "huffman coding"  # Example input string



# Main function to implement huffman coding
def huffman_code_tree(node, left=True, binString=''):
    
    
# Step 2: Calculate frequency of each character in the input string
frequency = {}
for char in input_string:
    if char in frequency:
        frequency[char] += 1
    else:
        frequency[char] = 1


# Step 3: Create tree nodes
nodes = [[char, freq] for char, freq in frequency.items()]



# Step 4: Main function to implement Huffman coding
while len(nodes) > 1:
    # Sort nodes based on frequency
    nodes = sorted(nodes, key=lambda x: x[1])

    # Pick two smallest nodes
    left = nodes.pop(0)
    right = nodes.pop(0)

    # Create a new node with combined frequency
    new_node = [[left, right], left[1] + right[1]]
    nodes.append(new_node)

# The final node is the Huffman tree
huffman_tree = nodes[0]


# Step 5: Generate Huffman codes
huffman_codes = {}

def generate_codes(tree, code=""):
    if isinstance(tree[0], str):  # If it's a leaf node
        huffman_codes[tree[0]] = code
    else:  # If it's an internal node, recurse
        generate_codes(tree[0][0], code + "0")
        generate_codes(tree[0][1], code + "1")

generate_codes(huffman_tree)



# Step 6: Print the characters and their Huffman codes
print("Character | Huffman Code")
print("-------------------------")
for char, code in huffman_codes.items():
    print(f"    {char}    |    {code}")

```
## Output:

### Print the characters and its huffmancode
<br>
<br>
<br><img width="194" height="266" alt="image" src="https://github.com/user-attachments/assets/c24d6845-e4e0-4e92-ae4d-a9bb1900e869" />

<br>
<br>
<br>



## Result
Thus the huffman coding was implemented to compress the data using python programming.
