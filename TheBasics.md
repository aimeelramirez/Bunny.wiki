
### The Basics 📚

Reference Guide to go back to if needed.😉

Please take note of the following information:

These images will assist you in understanding the commonly used abbreviations in knitting patterns. Enjoy your knitting! 🧶


### What is what?

![IMG_5590](https://github.com/user-attachments/assets/e5f61698-9cc1-40b7-b9c0-9b9e29e6ff9f)



Let's break it down:

### Knitting [Variables](#variables) and Their Usage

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

### Functions 🔧

| Function Name      | Description                                                                                              | Example Usage                                                |
|--------------------|----------------------------------------------------------------------------------------------------------|--------------------------------------------------------------|
| **describe_pattern** | Describes the pattern based on the number of knit and purl stitches and the side (RS/WS)                | `describe_pattern(10, 5, stitch_node, True)`                 |
| **describe_stitch**  | Describes how to slip the next stitch(es) knitwise                                                      | `describe_stitch(20)` returns "slip the next 20 stitches knitwise" |


This is a beginner's guide to starting a small project.

![Image](https://github.com/user-attachments/assets/a0c51cb8-6f88-4013-abdf-864abc4226b8)

## Variables:
<u>
k - knit (Number Type) 🧶</u>
<u> <br/>
p - purl (Number Type) ➰</u>

![Knit and Purl](https://github.com/user-attachments/assets/77f657c0-79da-48bc-b5d7-06d4e48bb30f)

<u>
Pattern - pattern (Object that has knit and purl types) ➿</u>
<br/>
Example:
Simple Pattern Repeat:
- Work in a 2x2 Rib pattern (k2, p2) for 6 inches.

In simpler terms:
Knit 2 stitches, purl 2 stitches, and repeat this sequence across each row until the piece measures 6 inches.

🙂‍↔️ In my purse or pocket... I wouldn't carry around a needle with built-in measurements, pull out my phone to measure the distance between each loop/loom, or have a handy dandy ruler in my Mary Poppins's bag. This would be tracked via video capturing on checking real-time rendering.

<u>
4. rep - repeat (Number type) 🔄</u>
An increase in the number of stitches is required.
Example: Repeat the stitch 10 times == rep * 10.

<br/><u>
5. Side (Boolean aka T or F to consider Node Tree) ➡️⬅️:</u>

RS - right side ✅
WS - wrong side ❌

This may seem straightforward, but as seen in the image above, note the difference in where the string starts on the right of the needle, leaving the point versus not tracking on capture.

 ![Right Side and Wrong Side](https://github.com/user-attachments/assets/ec69382c-3cb7-4373-b8db-2ff546cb34dd)

<u>5. Stitch(es) (Conditional Args) 🪡:</u>
St(s) - stitch(es)

 - Singular or Plural:
    - Example: "CO 20 sts" means "cast on 20 stitches."

In singular: "Slip next stitch knitwise" means "slip the next stitch knitwise." 

In human: 
This means to insert the right needle into the stitch on the left needle as if you're going to knit it, then slip the stitch off the left needle and onto the right needle, keeping the working yarn in its current position (not over the stitch).

Let's see how I could apply this knitting pattern case in Python, if not, apply it in another language:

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

### StitchNode Class ➿➰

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

### Describe Pattern Function ✍️

```python
def describe_pattern(knit_count, purl_count, stitch_node, what_side):
    return stitch_node.describe(knit_count, purl_count, what_side)
```

### Count the Stitches if Not Knitwise 🪡

```python
def describe_stitch(count):
    if count == 1:
        return "slip the next stitch knitwise"
    else:
        return f"slip the next {count} stitches knitwise"

description = describe_stitch(20)  # "slip the next 20 stitches knitwise"
```

As mentioned, multiple terms in knitting can be interpreted differently. 

### Execute the Program 🚀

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

# Create node tree and add nodes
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

PS. This isn't including handling errors, check out [Day 2](https://github.com/aimeelramirez/Bunny/wiki/Day-2-%E2%80%90-Real%E2%80%90Time-Loop-Counting-in-Knitting) for more details! 


Don't forget about self-care: 👍🏽

![IMG_5589](https://github.com/user-attachments/assets/c40580b9-4094-4eee-93ea-5354f635994f)

Additionally, I am currently open to opportunities for hire. If you have any openings, please feel free to reach out! 🚀