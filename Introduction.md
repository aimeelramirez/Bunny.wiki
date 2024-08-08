### Page 1: Introduction

Hello, my name is Aimee, and I'm creating something a bit different that might not be on everyone's radar.

One day while knitting, I realized that many people I've given my knitted gifts to didn't know where to start with knitting themselves, beyond finding a YouTube video to get them going (which is how I started). However, I found that understanding instructions like "knit one, purl two" was challenging to translate from videos or pictures to my own hands. Websites like Pinterest often linked to external blogs or stores, making the hobby a bit overwhelming to navigate.

For example, check out this pattern:
![Example of interest](https://www.theknitcrew.com/wp-content/uploads/2021/11/Quarantine-Knitting-KAL-Hug-Me-Later-11-Free-Knitted-Square-Patterns-For-Beginners-512x1024.jpg)

The availability of resources and the consistency of information can be hit or miss (e.g., I found three different methods for a waffle stitch). It's hard to sift through all these great free patterns to find one that fits the time you have and your preferences. I often wish I could just ask an AI to show me exactly what to get if I were a new knitter or crocheter. 

I've had my fair share of curiosity yarn that I don't use because of the quality or because the yarn was too thin or thick for simple projects like a beanie or coaster. For instance, the patterns available on [KnitPicks](https://www.knitpicks.com/patterns/free-knitting-patterns/c/300218?page=4) are great, but finding the right one can be time-consuming.

Welcome to this journey of simplifying knitting and crochet techniques. My goal is to make these crafts more accessible, so you, too, can enjoy simple knits and crochet methods.

Please take note of the following information:

These images will assist you in understanding the commonly used abbreviations in knitting patterns. Enjoy your knitting! 🧶

This is a beginner's guide to starting a small project.

![Image](https://github.com/user-attachments/assets/a0c51cb8-6f88-4013-abdf-864abc4226b8)

Variables:
k - knit (Number Type)
p - purl (Number Type)
 ![Knit and Purl](https://github.com/user-attachments/assets/77f657c0-79da-48bc-b5d7-06d4e48bb30f)


Pattern - pattern (Object that has knit and purl types)
Example:
Simple Pattern Repeat:
- Work in a 2x2 Rib pattern (k2, p2) for 6 inches.

In simpler terms:
Knit 2 stitches, purl 2 stitches, and repeat this sequence across each row until the piece measures 6 inches.

🙂‍↔️ In my purse or pocket... I wouldn't carry around a needle with built-in measurements pull out my phone to measure the distance between each loop/loom or have a handy dandy ruler in my Mary Poppins's bag. This would be tracked via video capturing on checking real-time rendering.

4. rep - repeat (Number type)
An increase in the number of stitches is required.
Example: Repeat the stitch 10 times == rep * 10.

Boolean type:
Side (Boolean aka T or F to consider Node Tree):

RS - right side
WS - wrong side

This may seem straightforward, but as seen in the image above, note the difference in where the string starts on the right of the needle, leaving the point versus not tracking on capture.

 ![Right Side and Wrong Side](https://github.com/user-attachments/assets/ec69382c-3cb7-4373-b8db-2ff546cb34dd)

5. Stitch(es) (Conditional Args):
St(s) - stitch(es)

 - Singular or Plural:
    - Example: "CO 20 sts" means "cast on 20 stitches."

In singular: "Slip next stitch knitwise" means "slip the next stitch knitwise." 

In human: 
This means to insert the right needle into the stitch on the left needle as if you're going to knit it, then slip the stitch off the left needle and onto the right needle, keeping the working yarn in its current position (not over the stitch).


Let's see how i could apply this knitting pattern case in python if not, apply it in another language:

### Node and NodeTree Classes

```python
class Node:
    def __init__(self, name, func=None, args=None):
        self.name = name
        self.func = func
        self.args = args or []

    def execute(self):
        if self.func:
            return self.func(*self.args)
        return None

class NodeTree:
    def __init__(self):
        self.nodes = []

    def add_node(self, node):
        self.nodes.append(node)

    def execute_all(self):
        return [node.execute() for node in self.nodes]
```

### StitchNode Class

```python
class StitchNode:
    def __init__(self, singular, plural, abbreviation, rs_description, ws_description):
        self.singular = singular
        self.plural = plural
        self.abbreviation = abbreviation
        self.rs_description = rs_description
        self.ws_description = ws_description

    def describe(self, knit_count, purl_count, is_right_side):
        side_description = self.rs_description if is_right_side else self.ws_description
        knit_description = f"{knit_count} knit" if knit_count == 1 else f"{knit_count} knits"
        purl_description = f"{purl_count} purl" if purl_count == 1 else f"{purl_count} purls"
        return f"{knit_description}, {purl_description} ({side_description})"
```

### Describe Pattern Function

```python
def describe_pattern(knit_count, purl_count, stitch_node, what_side):
    return stitch_node.describe(knit_count, purl_count, what_side)
```

# Count the Stitches if not knitwise

``` python
def describe_stitch(count):
    if count == 1:
        return "slip the next stitch knitwise"
    else:
        return f"slip the next {count} stitches knitwise"

description = describe_stitch(20)  # "slip the next 20 stitches knitwise"
```

As mentioned, multiple terms in knitting can be interpreted differently.
### Execute the Program

```python
# Instantiate a StitchNode object
stitch_node = StitchNode(
    singular="stitch",
    plural="stitches",
    abbreviation="st(s)",
    rs_description="RS",
    ws_description="WS"
)

# Create nodes

node_1 = Node(name="Pattern Description", func=describe_pattern, args=[10, 5, stitch_node, True])
node_2 = Node(name="Pattern Description", func=describe_pattern, args=[8, 12, stitch_node, False])
node_3 = Node(name="Stitch Description", func=describe_stitch, args=[20])

# Create node tree and nodes

node_tree = NodeTree()
# RS
node_tree.add_node(node_1)
# WS
node_tree.add_node(node_2)
# Stitch Description
node_tree.add_node(node_3)


# Show results
results = node_tree.execute_all()
for result in results:
    print(result)
```
Let's break it down:
Certainly! Here's a table for ease of usage that includes variables, their types, descriptions, and associated functions:

### Knitting Variables and Their Usage

| Variable Name | Type          | Description                                                                                   | Example/Function                                             |
|---------------|---------------|-----------------------------------------------------------------------------------------------|--------------------------------------------------------------|
| **k**         | Number        | Number of knit stitches                                                                        | `k = 10`                                                     |
| **p**         | Number        | Number of purl stitches                                                                        | `p = 5`                                                      |
| **Pattern**   | Object        | Object that has knit and purl types, representing a knitting pattern                           | `pattern = {"k": 2, "p": 2}`                                 |
| **rep**       | Number        | Number of times to repeat a stitch sequence                                                    | `rep = 10`                                                   |
| **RS**        | Boolean       | Right side of the knitting pattern                                                             | `RS = True`                                                  |
| **WS**        | Boolean       | Wrong side of the knitting pattern                                                             | `WS = False`                                                 |
| **St(s)**     | Conditional   | Represents stitch(es)                                                                          | `"CO 20 sts"` means "cast on 20 stitches"                    |
|               |               | Singular: "Slip next stitch knitwise"                                                          | `describe_stitch(1)` returns "slip the next stitch knitwise" |
|               |               | Plural: "Slip next stitches knitwise"                                                          | `describe_stitch(20)` returns "slip the next 20 stitches knitwise"|

### Functions

| Function Name      | Description                                                                                              | Example Usage                                                |
|--------------------|----------------------------------------------------------------------------------------------------------|--------------------------------------------------------------|
| **describe_pattern** | Describes the pattern based on the number of knit and purl stitches and the side (RS/WS)                | `describe_pattern(10, 5, stitch_node, True)`                 |
| **describe_stitch**  | Describes how to slip the next stitch(es) knitwise                                                      | `describe_stitch(20)` returns "slip the next 20 stitches knitwise" |



PS.
This isn't including handling errors, check out [Day 2](https://github.com/aimeelramirez/Bunny/wiki/Day-2-%E2%80%90-Real%E2%80%90Time-Loop-Counting-in-Knitting) for more details!





Additionally, I am currently open to opportunities for hire. If you have any openings, please feel free to reach out! 🚀