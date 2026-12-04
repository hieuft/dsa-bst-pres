---
# try also 'default' to start simple
theme: seriph
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
title: Binary tree
info: |
  ## Slidev Starter Template
  Presentation slides for developers.

  Learn more at [Sli.dev](https://sli.dev)
# apply UnoCSS classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-left
# enable Comark Syntax: https://comark.dev/syntax/markdown
comark: true
# duration of the presentation
duration: 35min
---

# Cây nhị phân (Binary tree)

Nhóm 1

---

# Tại sao có Binary tree?

|          | Binary tree  | Linked list   | Array         |
|----------|--------------|---------------|---------------|
| Tìm kiếm | $O(\log N)$ | $O(N)$        | $O(N)$        |
| Chèn/Sửa | $O(\log N)$ | $O(1) + O(N)$ | $O(1) + O(N)$ |
| Xóa      | $O(\log N)$ | $O(1) + O(N)$ | $O(1) + O(N)$ |

Binary tree tổ chức dữ liệu phân cấp để đưa độ phức tạp của các thao tác về $O(\log N)$

---

# 1. Cây nhị phân (Binary tree)

<br/>

<div class="text-center">

```mermaid
flowchart TD
  A((1)) --- B((2))
  A((1)) --- C((3))
  B --- D((4))
  B --- E((5))
  C --- G((6))
  C --- H((7))
```

</div>

---
layout: two-cols
layoutClass: gap-8
---

<style>
.slidev-vclick-hidden {
  display: none;
}
</style>

<v-switch>
  <template #0>

## 1.1. Định nghĩa

Cây nhị phân (binary tree) là cấu trúc dữ liệu dạng cây trong đó mỗi node 
có tối đa 2 con, gọi là con trái (left child) và con phải (right child)

  </template>

  <template #1>
<div>

## 1.2. Các thuật ngữ

- Root (Gốc)
- Parent (Cha)
- Child (Con)
- Leaf (Lá)
- Subtree (Cây con)
- Height (Chiều cao)
- Depth (Độ sâu)
- Complete binary tree (Cây nhị phân hoàn chỉnh)

</div>
  </template>

  <template #2> 
<div>

## 1.3. Tính chất

- Số nút tối đa ở độ sâu $h$ là $2^h$
- Số nút tối đa của cây có chiều cao $h$ là $2^{h + 1} - 1$
- Số nút tối thiểu của cây có chiều cao $h$ là $h + 1$
    
</div>
  </template>

  <template #3>
<div>

## 1.4. Duyệt cây

- Depth-first search (chiều sâu):
  - preorder: gốc $\rightarrow$ trái $\rightarrow$ phải
  - inorder: trái $\rightarrow$ gốc $\rightarrow$ phải
  - postorder: trái $\rightarrow$ phải $\rightarrow$ gốc
- Breadth-first search (chiều rộng): level order, duyệt từng tầng từ trên xuống dưới, từ trái sang phải

</div>
  </template>
</v-switch>

::right::

<v-switch>
  <template #-3>

```mermaid
flowchart TD
  A(("A")) --- B(("B"))
  A(("A")) --- C(("C"))
  B --- D(("D"))
  B --- E(("E"))
  C --- F(("F"))
  C --- G(("G"))
  D --- H(("H"))
  D --- I(("I"))
  E --- J(("J"))
  E --- Null1(("x"))


  classDef nullNode opacity:0;
  class Null1,Null2 nullNode;

  linkStyle 9 opacity:0;
```

  </template>

  <template #0>

<div>

```mermaid
flowchart TD
  A((1)) --- B((2))
  A((1)) --- C((3))
  B --- D((4))
  B --- E((5))
  C --- G((6))
  C --- H((7))
```

- preorder: `[1, 2, 4, 5, 3, 6, 7]`
- inorder: `[4, 2, 5, 1, 6, 3, 7]`
- postorder: `[4, 5, 2, 6, 7, 3, 1]`
- level order: `[1, 2, 3, 4, 5, 6, 7]`

</div>

  </template>

</v-switch>

---

# 2. Cây tìm kiếm nhị phân (Binary search tree)

<div class="text-center">

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))


  classDef nullNode opacity:0;
  class Null1,Null2 nullNode;

  linkStyle 4,9 opacity:0;
```

</div>

---
layout: two-cols
layoutClass: gap-8
transition: fade
---

## 2.1. Định nghĩa và tính chất BST

- Cấu trúc dự liệu dạng cây nhị phân
- Giá trị (khóa) của nút con trái nhỏ hơn nút cha
- Giá trị (khóa) của nút con phải lớn hơn nút cha

$\Rightarrow$ Duyệt inorder sẽ đưa ra thứ tự tăng dần của giá trị (khóa) của tất cả các nút

::right::

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))


  classDef nullNode opacity:0;
  class Null1,Null2 nullNode;

  linkStyle 4,9 opacity:0;
```

---
layout: two-cols
layoutClass: gap-8
transition: fade
---

## 2.2. Cài đặt

```python
class Node:
  def __init__(self, key, value):
    self.key = key
    self.value = value
    self.left_child = None
    self.right_child = None

class BinarySearchTree:
  def __init__(self):
    self.root = None

  def get(self, key):
    # ...

  def put(self, key, value):
    # ...

  def delete(self, key):
    # ...
```

---
layout: two-cols
layoutClass: gap-8
transition: fade
---

## 2.2. Cài đặt

### 2.2.1. Tìm kiếm

```python {1-13|8-9|10-11|12-13|1-13|10-11|10-11|8-9|8-9|5-6}{at:1}
def get(self, key):
  return self._get(self.root, key)

def _get(self, node, key):
  if node is None:
    return None

  if key < node.key:
    return self._get(node.left_child, key)
  elif key > node.key:
    return self._get(node.right_child, key)
  else:  # key == node.key
    return node.value
```

::right::

<v-switch>

  <template #0>

```python
get(6)
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))


  classDef nullNode opacity:0;
  class Null1,Null2 nullNode;

  linkStyle 4,9 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
```

  </template>

  <template #1>

```python
get(6)
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))


  classDef nullNode opacity:0;
  class Null1,Null2 nullNode;

  linkStyle 4,9 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000

  class A yellowNode
```

`6 < 8` rẽ trái

  </template>

  <template #2>

```python
get(6)
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))


  classDef nullNode opacity:0;
  class Null1,Null2 nullNode;

  linkStyle 4,9 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000

  class A blueNode
  class B yellowNode
```

`6 > 3` rẽ phải

  </template>

  <template #3>

```python
get(6)
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))


  classDef nullNode opacity:0;
  class Null1,Null2 nullNode;

  linkStyle 4,9 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000

  class A blueNode
  class B blueNode
  class E greenNode
```

`6 == 6` trả về `node.value`

  </template>

  <template #4>

```python
get(12)
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))


  classDef nullNode opacity:0;
  class Null1,Null2 nullNode;

  linkStyle 4,9 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
```

  </template>

  <template #5>

```python
get(12)
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))


  classDef nullNode opacity:0;
  class Null1,Null2 nullNode;

  linkStyle 4,9 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000

  class A yellowNode
```

`12 > 8` rẽ phải

  </template>

  <template #6>

```python
get(12)
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))


  classDef nullNode opacity:0;
  class Null1,Null2 nullNode;

  linkStyle 4,9 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000

  class A blueNode
  class C yellowNode
```

`12 > 10` rẽ phải

  </template>

  <template #7>

```python
get(12)
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))


  classDef nullNode opacity:0;
  class Null1,Null2 nullNode;

  linkStyle 4,9 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000

  class A blueNode
  class C blueNode
  class F yellowNode
```

`12 < 14` rẽ trái

  </template>

  <template #8>

```python
get(12)
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))


  classDef nullNode opacity:0;
  class Null1,Null2 nullNode;

  linkStyle 4,9 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000

  class A blueNode
  class C blueNode
  class F blueNode
  class I yellowNode
```

`12 < 13` rẽ trái

  </template>

  <template #9>

```python
get(12)
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))


  classDef nullNode opacity:0;
  class Null1,Null2 nullNode;

  linkStyle 4,9 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000

  class A blueNode
  class C blueNode
  class F blueNode
  class I redNode
```

Không có nút cần tìm trả về `None`

  </template>

</v-switch>

---
layout: two-cols
layoutClass: gap-8
transition: fade
---

## 2.2. Cài đặt

### 2.2.2. Chèn/sửa

```python {1-19|12-15|8-11|5-6|1-19|8-11|12-15|12-15|16-17}{at:1}
def put(self, key, value):
  self.root = self._put(self.root, key, value)

def _put(self, node, key, value):
  if node is None:
    return Node(key, value)

  if key < node.key:
    node.left_child = (
      self._put(node.left_child, key, value)
    )
  elif key > node.key:
    node.right_child = (
      self._put(node.right_child, key, value)
    )
  else: # key == node.key
    node.value = value

  return node
```

::right::

<v-switch>

  <template #0>

```python
put(9, 'nine')
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))


  classDef nullNode opacity:0;
  class Null1,Null2 nullNode;

  linkStyle 4,9 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
```

  </template>


  <template #1>

```python
put(9, 'nine')
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))


  classDef nullNode opacity:0;
  class Null1,Null2 nullNode;

  linkStyle 4,9 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000

  class A yellowNode
```

`9 > 8` rẽ phải

  </template>

  <template #2>

```python
put(9, 'nine')
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))


  classDef nullNode opacity:0;
  class Null1,Null2 nullNode;

  linkStyle 4,9 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000

  class A blueNode
  class C yellowNode
```

`9 < 10` rẽ trái

  </template>

  <template #3>

```python
put(9, 'nine')
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- new9((9))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))


  classDef nullNode opacity:0;
  class Null2 nullNode;

  linkStyle 9 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000

  class A blueNode
  class C blueNode
  class new9 greenNode
```

Tạo nút mới có `key = 9` và `value = 'nine'`

  </template>

  <template #4>

```python
put(7, 'six')
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- new9((9))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))


  classDef nullNode opacity:0;
  class Null2 nullNode;

  linkStyle 9 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
```

  </template>

  <template #5>

```python
put(7, 'six')
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- new9((9))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))


  classDef nullNode opacity:0;
  class Null2 nullNode;

  linkStyle 9 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000

  class A yellowNode
```

`7 < 8` rẽ trái

  </template>

  <template #6>

```python
put(7, 'six')
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- new9((9))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))


  classDef nullNode opacity:0;
  class Null2 nullNode;

  linkStyle 9 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000

  class A blueNode
  class B yellowNode
```

`7 > 3` rẽ phải

  </template>

  <template #7>

```python
put(7, 'six')
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- new9((9))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))


  classDef nullNode opacity:0;
  class Null2 nullNode;

  linkStyle 9 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000

  class A,B blueNode
  class E yellowNode
```

`7 > 6` rẽ phải

  </template>

  <template #8>

```python
put(7, 'six')
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- new9((9))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))


  classDef nullNode opacity:0;
  class Null2 nullNode;

  linkStyle 9 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000

  class A,B,E blueNode
  class H greenNode
```

`7 == 7` sửa giá trị `node.value` hiện tại

  </template>

</v-switch>

---
layout: two-cols
layoutClass: gap-8
transition: fade
---

<style>
.col-left .slidev-code {
  font-size: 10px !important;
  line-height: 1.5 !important;
}
.mermaid {
  display: inline-block;
}
</style>

## 2.2. Cài đặt

### 2.2.3. Xóa (Hibbard deletion)

```python {1-28|10-11|10-11|8-9|12-27|13-14|1-28|1-28|10-11|12-27|15-16|1-28|8-9|12-27|18|19-20|22-23|25-27|8-9|12-27|13-14|1-28}{at:1}
def delete(self, key):
  self.root = self._delete(self.root, key)

def _delete(self, node, key):
  if node is None:
    return None

  if key < node.key:
    node.left_child = self._delete(node.left_child, key)
  elif key > node.key:
    node.right_child = self._delete(node.right_child, key)
  else:
    if node.left_child is None:
      return node.right_child
    if node.right_child is None:
      return node.left_child

    min_right_child = node.right_child
    while min_right_child.left_child is not None:
      min_right_child = min_right_child.left_child

    node.key = min_right_child.key
    node.value = min_right_child.value
    
    node.right_child = (
      self._delete(node.right_child, min_right_child.key)
    )
  return node
```

::right::

<v-switch>

  <template #0>

```python
delete(13)
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))
  I --- Null3(("x"))
  I --- Null4(("x"))

  classDef nullNode opacity:0;
  class Null1,Null2,Null3,Null4 nullNode;

  linkStyle 4,9,10,11 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
```

  </template>

  <template #1>

```python
delete(13)
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))
  I --- Null3(("x"))
  I --- Null4(("x"))

  classDef nullNode opacity:0;
  class Null1,Null2,Null3,Null4 nullNode;

  linkStyle 4,9,10,11 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000

  class A yellowNode
```

`13 > 8` rẽ phải

  </template>

  <template #2>

```python
delete(13)
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))
  I --- Null3(("x"))
  I --- Null4(("x"))

  classDef nullNode opacity:0;
  class Null1,Null2,Null3,Null4 nullNode;

  linkStyle 4,9,10,11 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000

  class A blueNode
  class C yellowNode
```

`13 > 10` rẽ phải

  </template>

  <template #3>

```python
delete(13)
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))
  I --- Null3(("x"))
  I --- Null4(("x"))

  classDef nullNode opacity:0;
  class Null1,Null2,Null3,Null4 nullNode;

  linkStyle 4,9,10,11 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000

  class A,C blueNode
  class F yellowNode
```

`13 < 14` rẽ trái

  </template>

  <template #4>

```python
delete(13)
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))
  I --- Null3(("x"))
  I --- Null4(("x"))

  classDef nullNode opacity:0;
  class Null1,Null2,Null3,Null4 nullNode;

  linkStyle 4,9,10,11 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class A,C,F blueNode
  class I redNode
```

`13 == 13`

  </template>

  <template #5>

```python
delete(13)
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I(("None"))
  F --- Null2(("x"))
  I --- Null3(("x"))
  I --- Null4(("x"))

  classDef nullNode opacity:0;
  class Null1,Null2,Null3,Null4 nullNode;

  linkStyle 4,9,10,11 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d;
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d;
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a;
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000;
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px;

  class A,C,F blueNode
  class I ghostNode
```

Thay `None` vào vị trí của `13`

  </template>

  <template #6>

```python
delete(13)
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I(("None"))
  F --- Null2(("x"))
  I --- Null3(("x"))
  I --- Null4(("x"))

  classDef nullNode opacity:0;
  class Null1,Null2,Null3,Null4,I nullNode;

  linkStyle 4,8,9,10,11 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d;
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d;
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a;
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000;
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px;
```

Thay `None` vào vị trí của `13`

  </template>

  <template #7>

```python
delete(10)
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))
  I --- Null3(("x"))
  I --- Null4(("x"))

  classDef nullNode opacity:0;
  class Null1,Null2,Null3,Null4 nullNode;

  linkStyle 4,9,10,11 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
```

  </template>

  <template #8>

```python
delete(10)
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))
  I --- Null3(("x"))
  I --- Null4(("x"))

  classDef nullNode opacity:0;
  class Null1,Null2,Null3,Null4 nullNode;

  linkStyle 4,9,10,11 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000

  class A yellowNode
```

`10 > 8` rẽ phải

  </template>

  <template #9>

```python
delete(10)
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))
  I --- Null3(("x"))
  I --- Null4(("x"))

  classDef nullNode opacity:0;
  class Null1,Null2,Null3,Null4 nullNode;

  linkStyle 4,9,10,11 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000

  class A blueNode
  class C redNode
```

`10 == 10`

  </template>

  <template #10>

```python
delete(10)
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((14))
  B --- D((1))
  B --- E((6))
  C --- Null1((13))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))
  I --- Null3(("x"))
  I --- Null4(("x"))

  classDef nullNode opacity:0;
  class Null2,Null3,Null4,I,F nullNode;

  linkStyle 5,8,9,10,11 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
```

Không có nhánh trái

Xóa bỏ `10` và nối nhánh phải vào luôn

  </template>

  <template #11>

```python
delete(3)
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))
  I --- Null3(("x"))
  I --- Null4(("x"))

  classDef nullNode opacity:0;
  class Null1,Null2,Null3,Null4 nullNode;

  linkStyle 4,9,10,11 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
```

  </template>

  <template #12>

```python
delete(3)
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))
  I --- Null3(("x"))
  I --- Null4(("x"))

  classDef nullNode opacity:0;
  class Null1,Null2,Null3,Null4 nullNode;

  linkStyle 4,9,10,11 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000

  class A yellowNode
```

`3 < 8` rẽ phải

  </template>

  <template #13>

```python
delete(3)
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))
  I --- Null3(("x"))
  I --- Null4(("x"))

  classDef nullNode opacity:0;
  class Null1,Null2,Null3,Null4 nullNode;

  linkStyle 4,9,10,11 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000

  class A blueNode
  class B yellowNode
```

`3 == 3`

  </template>

  <template #14>

```python
delete(3)
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))
  I --- Null3(("x"))
  I --- Null4(("x"))

  classDef nullNode opacity:0;
  class Null1,Null2,Null3,Null4 nullNode;

  linkStyle 4,9,10,11 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000

  class A blueNode
  class B redNode
  class E yellowNode
```

Tìm nút nhỏ nhất nhánh bên phải của `3`

  </template>

  <template #15>

```python
delete(3)
```

```mermaid
flowchart TD
  A((8)) --- B((3))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))
  I --- Null3(("x"))
  I --- Null4(("x"))

  classDef nullNode opacity:0;
  class Null1,Null2,Null3,Null4 nullNode;

  linkStyle 4,9,10,11 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000

  class A,E blueNode
  class B redNode
  class G yellowNode
```

Nút nhỏ nhất nhánh bên phải của `3` là `4`

  </template>

  <template #16>

```python
delete(3)
```

```mermaid
flowchart TD
  A((8)) --- B((4))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))
  I --- Null3(("x"))
  I --- Null4(("x"))

  classDef nullNode opacity:0;
  class Null1,Null2,Null3,Null4 nullNode;

  linkStyle 4,9,10,11 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000

  class A blueNode
  class B greenNode
  class G redNode
```

Thay `4` vào vị trí của `3`

  </template>

  <template #17>

```python
_delete(Node(6), 3)
```

```mermaid
flowchart TD
  A((8)) --- B((4))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))
  I --- Null3(("x"))
  I --- Null4(("x"))

  classDef nullNode opacity:0;
  class Null1,Null2,Null3,Null4 nullNode;

  linkStyle 4,9,10,11 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000

  class A blueNode
  class B greenNode
  class G redNode
```

Xóa nút `4` trong nhánh `6`

  </template>

  <template #18>

```python
_delete(Node(6), 3)
```

```mermaid
flowchart TD
  A((8)) --- B((4))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))
  I --- Null3(("x"))
  I --- Null4(("x"))

  classDef nullNode opacity:0;
  class Null1,Null2,Null3,Null4 nullNode;

  linkStyle 4,9,10,11 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000

  class A blueNode
  class B greenNode
  class E yellowNode
  class G redNode
```

`4 < 6` rẽ trái

  </template>

  <template #19>

```python
_delete(Node(6), 3)
```

```mermaid
flowchart TD
  A((8)) --- B((4))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G((4))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))
  I --- Null3(("x"))
  I --- Null4(("x"))

  classDef nullNode opacity:0;
  class Null1,Null2,Null3,Null4 nullNode;

  linkStyle 4,9,10,11 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000

  class A,E blueNode
  class B greenNode
  class G yellowNode
```

`4 == 4`

  </template>

  <template #20>

```python
_delete(Node(6), 3)
```

```mermaid
flowchart TD
  A((8)) --- B((4))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G(("None"))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))
  I --- Null3(("x"))
  I --- Null4(("x"))

  classDef nullNode opacity:0;
  class Null1,Null2,Null3,Null4 nullNode;

  linkStyle 4,9,10,11 opacity:0;
  linkStyle 6 stroke-dasharray:3 3;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class A,E blueNode
  class B greenNode
  class G ghostNode
```

Thay `None` vào vị trí `4`

  </template>

  <template #21>

```python
_delete(Node(6), 3)
```

```mermaid
flowchart TD
  A((8)) --- B((4))
  A((8)) --- C((10))
  B --- D((1))
  B --- E((6))
  C --- Null1(("x"))
  C --- F((14))
  E --- G(("None"))
  E --- H((7))
  F --- I((13))
  F --- Null2(("x"))
  I --- Null3(("x"))
  I --- Null4(("x"))

  classDef nullNode opacity:0;
  class Null1,Null2,Null3,Null4,G nullNode;

  linkStyle 4,6,9,10,11 opacity:0;

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px
```

Thay `None` vào vị trí `4`

  </template>

</v-switch>

---
layout: two-cols
layoutClass: gap-8
transition: fade
---

## 2.3. Hạn chế của BST

### 2.3.1. Suy biến tuyến tính

- Khi chèn nút vào BST theo thứ tự key tăng dần (hoặc giảm dần) thì cây 
sẽ bị suy biến thành dạng Linked list dài, với chiều cao $h = N - 1$
- Độ phức tạp của các thao tác lúc này là $O(N)$

::right::

```mermaid
flowchart TD
  A((1)) --- Null1((0))
  A((1)) --- B((2))
  B --- Null2((0))
  B --- C((3))
  C --- Null3((0))
  C --- D((4))
  D --- Null4((0))
  D --- E((5))

  linkStyle 0,2,4,6 opacity:0;
  classDef nullNode opacity:0;

  class Null1,Null2,Null3,Null4 nullNode
```

---
transition: fade
---

## 2.3. Hạn chế của BST

### 2.3.1. Bất đối xứng khi xóa Hibbard

- Luôn chọn lấy nút thay thế từ một hướng làm giảm dần chiều cao của nhánh đó.
- Với 1 cây BST được khởi tạo ngẫu nhiên, có chiều cao trung bình $O(\log N)$, 
sau khoảng $O(N^2)$ cặp thao tác thêm và xóa theo kiểu Hibbard, chiều cao của 
cây sẽ tăng lên mức $O(\sqrt{N})$

---
transition: fade
---

## 2.4. Đánh giá độ phức tạp

Độ phức tạp không gian để lưu trữ cây: $O(N)$

| Thao tác | Thời gian trung bình | Thời gian xấu nhất | Không gian trung bình | Không gian xấu nhất |
|----------|------------------------|------------|------------------|-----|
| Tìm kiếm | $O(\log N)$           | $O(N)$     | $O(\log N)$ | $O(N)$ |
| Chèn/Sửa | $O(\log N)$           | $O(N)$     | $O(\log N)$ | $O(N)$ |
| Xóa      | $O(\log N)$           | $O(N)$     | $O(\log N)$ | $O(N)$ |

---

# 3. Cây thứ tự bộ phân (Heap)

<div class="text-center">

```mermaid
flowchart TD
  A((100))
  B((19))
  C((36))
  D((17))
  E((3))
  F((25))
  G((1))
  H((2))
  K((7))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- K

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px
```

</div>

---
transition: fade
---

## 3.1. Định nghĩa

- Là cấu trúc dự liệu dang cây nhị phân hoàn chỉnh
- Thỏa mãn tính chất so sánh giữa cha và con

| Đặc điểm           | Cây tìm kiếm nhị phân (BST)                      | Cây thứ tự bộ phận (Max-Heap)                                   |
|--------------------|--------------------------------------------------|-----------------------------------------------------------------|
| Quan hệ thứ tự     | $\text{Con trái} < \text{Cha} < \text{Con phải}$ | $\text{Cha} > \text{Cả 2 con}$ (không phân biệt trái–phải)      |
| Hình dạng cây      | Cây nhị phân tùy ý (có thể bị lệch)              | Bắt buộc là Cây nhị phân hoàn chỉnh                             |
| Thao tác mạnh nhất | Tìm kiếm bất kỳ, tìm theo khoảng $O(\log N)$     | Truy xuất phần tử lớn nhất $O(1)$, xóa max $O(\log N)$         |
| Cấu trúc lưu trữ   | Nút liên kết bằng con trỏ (left, right)          | Mảng 1 chiều (không tốn bộ nhớ lưu con trỏ)                     |

---
layout: two-cols
layoutClass: gap-8
transition: fade
---

## 3.2. Cài đặt

```python
class MaxHeap:
  def __init__(self, items=None):
    self.a = []
    if items:
      self.build_heap(items)
  
  def _swap(self, i, j):
    self.a[i], self.a[j] = self.a[j], self.a[i]

  def _swim(self, k):
    # ...

  def _sink(self, k):
    # ...

  def insert(self, key):
    # ...

  def del_max(self):
    # ...

  def build_heap(self, arr):
    # ...
```

::right::

Sử dụng mảng `a`, 0-index:
- Cha của nút `a[k]` là nút `a[(k - 1) // 2]`
- Con trái của nút `a[k]` là `a[2 * k + 1]`
- Con phải của nút `a[k]` là `a[2 * k + 2]`

```mermaid
flowchart TD
  A((0))
  B((1))
  C((2))
  D((3))
  E((4))
  F((5))
  G((6))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G

  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px
```

---
layout: two-cols
layoutClass: gap-8
transition: fade
---

## 3.2. Cài đặt

### 3.2.1. `_swim` - bơi lên 

```python
def _swim(self, k):
  while k > 0 and self.a[k] > self.a[(k - 1) // 2]:
    parent = (k - 1) // 2
    self._swap(k, parent)
    k = parent
```

::right::

<v-switch>

  <template #0>

```python
_swim(9)
```

```mermaid
flowchart TD
  A((100))
  B((19))
  C((36))
  D((17))
  E((3))
  F((25))
  G((1))
  H((2))
  I((7))
  J((21))
  K((23))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class K nullNode;

  linkStyle 9 opacity:0;
```

  </template>

  <template #1>

```python
_swim(9)
```

```mermaid
flowchart TD
  A((100))
  B((19))
  C((36))
  D((17))
  E((3))
  F((25))
  G((1))
  H((2))
  I((7))
  J((21))
  K((23))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class E yellowNode;
  class J redNode;

  class K nullNode;

  linkStyle 9 opacity:0;
```

```
k = 9
parent = (k - 1) // 2 = 4
```

  </template>

  <template #2>

```python
_swim(9)
```

```mermaid
flowchart TD
  A((100))
  B((19))
  C((36))
  D((17))
  E((21))
  F((25))
  G((1))
  H((2))
  I((7))
  J((3))
  K((23))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class B yellowNode;
  class E redNode;

  class K nullNode;

  linkStyle 9 opacity:0;
```

```
k = 4
parent = (k - 1) // 2 = 1
```

  </template>

  <template #3>

```python
_swim(9)
```

```mermaid
flowchart TD
  A((100))
  B((21))
  C((36))
  D((17))
  E((19))
  F((25))
  G((1))
  H((2))
  I((7))
  J((3))
  K((23))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class A yellowNode;
  class B redNode;

  class K nullNode;

  linkStyle 9 opacity:0;
```

```
k = 1
parent = (k - 1) // 2 = 0
```

  </template>

  <template #4>

```python
_swim(9)
```

```mermaid
flowchart TD
  A((100))
  B((21))
  C((36))
  D((17))
  E((19))
  F((25))
  G((1))
  H((2))
  I((7))
  J((3))
  K((23))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class K nullNode;

  linkStyle 9 opacity:0;
```

  </template>

</v-switch>

---
layout: two-cols
layoutClass: gap-8
transition: fade
---

## 3.2. Cài đặt

### 3.2.2. `_sink` - chìm xuống

```python
def _sink(self, k):
  n = len(self.a)
  while 2 * k + 1 < n:
    j = 2 * k + 1

    if j + 1 < n and self.a[j] < self.a[j + 1]:
      j += 1

    if self.a[k] >= self.a[j]:
      break

    self._swap(k, j)
    k = j
```

::right::

<v-switch>

  <template #0>

```python
_sink(0)
```

```mermaid
flowchart TD
  A((18))
  B((31))
  C((26))
  D((19))
  E((17))
  F((25))
  G((1))
  H((2))
  I((7))
  J((3))
  K((23))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class K nullNode;

  linkStyle 9 opacity:0;
```

  </template>

  <template #1>

```python
_sink(0)
```

```mermaid
flowchart TD
  A((18))
  B((31))
  C((26))
  D((19))
  E((17))
  F((25))
  G((1))
  H((2))
  I((7))
  J((3))
  K((23))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class K nullNode;

  class A greenNode;

  linkStyle 9 opacity:0;
```

```
k = 0
j = 1
```

  </template>

  <template #2>

```python
_sink(0)
```

```mermaid
flowchart TD
  A((31))
  B((18))
  C((26))
  D((19))
  E((17))
  F((25))
  G((1))
  H((2))
  I((7))
  J((3))
  K((23))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class K nullNode;

  class B greenNode;

  linkStyle 9 opacity:0;
```

```
k = 1
j = 3
```

  </template>

  <template #3>

```python
_sink(0)
```

```mermaid
flowchart TD
  A((31))
  B((19))
  C((26))
  D((18))
  E((17))
  F((25))
  G((1))
  H((2))
  I((7))
  J((3))
  K((23))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class K nullNode;

  class D greenNode;

  linkStyle 9 opacity:0;
```

```
k = 3
j = 8
```

  </template>

  <template #4>

```python
_sink(0)
```

```mermaid
flowchart TD
  A((31))
  B((19))
  C((26))
  D((18))
  E((17))
  F((25))
  G((1))
  H((2))
  I((7))
  J((3))
  K((23))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class K nullNode;

  linkStyle 9 opacity:0;
```

  </template>

</v-switch>

---
layout: two-cols
layoutClass: gap-8
transition: fade
---

## 3.2. Cài đặt

### 3.2.3. Chèn

```python
def insert(self, key):
  self.a.append(key)
  self._swim(len(self.a) - 1)
```

::right::

<v-switch>

  <template #0>

```python
insert(35)
```

```mermaid
flowchart TD
  A((31))
  B((19))
  C((26))
  D((18))
  E((17))
  F((25))
  G((1))
  H((2))
  I((7))
  J((3))
  K((23))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class K nullNode;

  linkStyle 9 opacity:0;
```

  </template>

  <template #1>

```python
insert(35)
```

```mermaid
flowchart TD
  A((31))
  B((19))
  C((26))
  D((18))
  E((17))
  F((25))
  G((1))
  H((2))
  I((7))
  J((3))
  K((35))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class K greenNode;
```

  </template>

  <template #2>

```python
insert(35)
```

```mermaid
flowchart TD
  A((31))
  B((19))
  C((26))
  D((18))
  E((35))
  F((25))
  G((1))
  H((2))
  I((7))
  J((3))
  K((17))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class E greenNode;
```

  </template>

  <template #3>

```python
insert(35)
```

```mermaid
flowchart TD
  A((31))
  B((35))
  C((26))
  D((18))
  E((19))
  F((25))
  G((1))
  H((2))
  I((7))
  J((3))
  K((17))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class B greenNode;
```

  </template>

  <template #4>

```python
insert(35)
```

```mermaid
flowchart TD
  A((35))
  B((31))
  C((26))
  D((18))
  E((19))
  F((25))
  G((1))
  H((2))
  I((7))
  J((3))
  K((17))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class A greenNode;
```

  </template>

  <template #5>

```python
insert(35)
```

```mermaid
flowchart TD
  A((35))
  B((31))
  C((26))
  D((18))
  E((19))
  F((25))
  G((1))
  H((2))
  I((7))
  J((3))
  K((17))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px
```

  </template>

</v-switch>

---
layout: two-cols
layoutClass: gap-8
transition: fade
---

## 3.2. Cài đặt

### 3.2.4. Xóa phần tử lớn nhất

```python
def del_max(self):
  if self.is_empty():
    return None

  max_value = self.a[0]
  self._swap(0, len(self.a) - 1)
  self.a.pop()

  if not self.is_empty():
    self._sink(0)
  return max_value
```

::right::

<v-switch>

  <template #0>

```python
del_max()
```

```mermaid
flowchart TD
  A((35))
  B((31))
  C((26))
  D((18))
  E((19))
  F((25))
  G((1))
  H((2))
  I((7))
  J((3))
  K((17))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px
```

  </template>

  <template #1>

```python
del_max()
```

```mermaid
flowchart TD
  A((17))
  B((31))
  C((26))
  D((18))
  E((19))
  F((25))
  G((1))
  H((2))
  I((7))
  J((3))
  K((35))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class A greenNode;
  class K redNode;
```

```
max_value = 35
```

  </template>

  <template #2>

```python
del_max()
```

```mermaid
flowchart TD
  A((17))
  B((31))
  C((26))
  D((18))
  E((19))
  F((25))
  G((1))
  H((2))
  I((7))
  J((3))
  K((35))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class A greenNode;
  class K nullNode;

  linkStyle 9 opacity:0;
```

```
max_value = 35
```

  </template>

  <template #3>

```python
del_max()
```

```mermaid
flowchart TD
  A((31))
  B((17))
  C((26))
  D((18))
  E((19))
  F((25))
  G((1))
  H((2))
  I((7))
  J((3))
  K((35))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class B greenNode;
  class K nullNode;

  linkStyle 9 opacity:0;
```

```
max_value = 35
```

  </template>

  <template #4>

```python
del_max()
```

```mermaid
flowchart TD
  A((31))
  B((19))
  C((26))
  D((18))
  E((17))
  F((25))
  G((1))
  H((2))
  I((7))
  J((3))
  K((35))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class E greenNode;
  class K nullNode;

  linkStyle 9 opacity:0;
```

```
max_value = 35
```

  </template>

</v-switch>

---
layout: two-cols
layoutClass: gap-8
transition: fade
---

## 3.2. Cài đặt

### 3.2.5. Dựng Max-heap nhanh tại chỗ

```python
def build_heap(self, arr):
  self.a = list(arr)
  for k in range(len(self.a) // 2 - 1, -1, -1):
    self._sink(k)
```

::right::

<v-switch>

  <template #0>

```
build_heap(arr=[20, 14, 33, 17, 35, 47, 13, 5, 23, 44])
```

```mermaid
flowchart TD
  A((20))
  B((14))
  C((33))
  D((17))
  E((35))
  F((47))
  G((13))
  H((5))
  I((23))
  J((44))
  K((5))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class K nullNode;

  class A,B,C,D,E blueNode

  linkStyle 9 opacity:0;
```

  </template>

  <template #1>

```
build_heap(arr=[20, 14, 33, 17, 35, 47, 13, 5, 23, 44])
```

```mermaid
flowchart TD
  A((20))
  B((14))
  C((33))
  D((17))
  E((35))
  F((47))
  G((13))
  H((5))
  I((23))
  J((44))
  K((5))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class K nullNode;

  class E greenNode;
  class A,B,C,D blueNode

  linkStyle 9 opacity:0;
```

`_sink(4)`

  </template>

  <template #2>

```
build_heap(arr=[20, 14, 33, 17, 35, 47, 13, 5, 23, 44])
```

```mermaid
flowchart TD
  A((20))
  B((14))
  C((33))
  D((17))
  E((44))
  F((47))
  G((13))
  H((5))
  I((23))
  J((35))
  K((5))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class K nullNode;

  class J greenNode;
  class A,B,C,D blueNode

  linkStyle 9 opacity:0;
```

`_sink(4)`

  </template>

  <template #3>

```
build_heap(arr=[20, 14, 33, 17, 35, 47, 13, 5, 23, 44])
```

```mermaid
flowchart TD
  A((20))
  B((14))
  C((33))
  D((17))
  E((44))
  F((47))
  G((13))
  H((5))
  I((23))
  J((35))
  K((5))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class K nullNode;

  class D greenNode;
  class A,B,C blueNode

  linkStyle 9 opacity:0;
```

`_sink(3)`

  </template>

  <template #4>

```
build_heap(arr=[20, 14, 33, 17, 35, 47, 13, 5, 23, 44])
```

```mermaid
flowchart TD
  A((20))
  B((14))
  C((33))
  D((23))
  E((44))
  F((47))
  G((13))
  H((5))
  I((17))
  J((35))
  K((5))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class K nullNode;

  class I greenNode;
  class A,B,C blueNode

  linkStyle 9 opacity:0;
```

`_sink(3)`

  </template>

  <template #5>

```
build_heap(arr=[20, 14, 33, 17, 35, 47, 13, 5, 23, 44])
```

```mermaid
flowchart TD
  A((20))
  B((14))
  C((33))
  D((23))
  E((44))
  F((47))
  G((13))
  H((5))
  I((17))
  J((35))
  K((5))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class K nullNode;

  class C greenNode;
  class A,B blueNode

  linkStyle 9 opacity:0;
```

`_sink(2)`

  </template>

  <template #6>

```
build_heap(arr=[20, 14, 33, 17, 35, 47, 13, 5, 23, 44])
```

```mermaid
flowchart TD
  A((20))
  B((14))
  C((47))
  D((23))
  E((44))
  F((33))
  G((13))
  H((5))
  I((17))
  J((35))
  K((5))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class K nullNode;

  class F greenNode;
  class A,B blueNode

  linkStyle 9 opacity:0;
```

`_sink(2)`

  </template>

  <template #7>

```
build_heap(arr=[20, 14, 33, 17, 35, 47, 13, 5, 23, 44])
```

```mermaid
flowchart TD
  A((20))
  B((14))
  C((47))
  D((23))
  E((44))
  F((33))
  G((13))
  H((5))
  I((17))
  J((35))
  K((5))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class K nullNode;

  class B greenNode;
  class A blueNode

  linkStyle 9 opacity:0;
```

`_sink(1)`

  </template>

  <template #8>

```
build_heap(arr=[20, 14, 33, 17, 35, 47, 13, 5, 23, 44])
```

```mermaid
flowchart TD
  A((20))
  B((44))
  C((47))
  D((23))
  E((14))
  F((33))
  G((13))
  H((5))
  I((17))
  J((35))
  K((5))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class K nullNode;

  class E greenNode;
  class A blueNode

  linkStyle 9 opacity:0;
```

`_sink(1)`

  </template>

  <template #9>

```
build_heap(arr=[20, 14, 33, 17, 35, 47, 13, 5, 23, 44])
```

```mermaid
flowchart TD
  A((20))
  B((44))
  C((47))
  D((23))
  E((35))
  F((33))
  G((13))
  H((5))
  I((17))
  J((14))
  K((5))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class K nullNode;

  class J greenNode;
  class A blueNode

  linkStyle 9 opacity:0;
```

`_sink(1)`

  </template>

  <template #10>

```
build_heap(arr=[20, 14, 33, 17, 35, 47, 13, 5, 23, 44])
```

```mermaid
flowchart TD
  A((20))
  B((44))
  C((47))
  D((23))
  E((35))
  F((33))
  G((13))
  H((5))
  I((17))
  J((14))
  K((5))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class K nullNode;

  class A greenNode;

  linkStyle 9 opacity:0;
```

`_sink(0)`

  </template>

  <template #11>

```
build_heap(arr=[20, 14, 33, 17, 35, 47, 13, 5, 23, 44])
```

```mermaid
flowchart TD
  A((47))
  B((44))
  C((20))
  D((23))
  E((35))
  F((33))
  G((13))
  H((5))
  I((17))
  J((14))
  K((5))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class K nullNode;

  class C greenNode;

  linkStyle 9 opacity:0;
```

`_sink(0)`

  </template>

  <template #12>

```
build_heap(arr=[20, 14, 33, 17, 35, 47, 13, 5, 23, 44])
```

```mermaid
flowchart TD
  A((47))
  B((44))
  C((33))
  D((23))
  E((35))
  F((20))
  G((13))
  H((5))
  I((17))
  J((14))
  K((5))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class K nullNode;

  class F greenNode;

  linkStyle 9 opacity:0;
```

`_sink(0)`

  </template>

  <template #13>

```
build_heap(arr=[20, 14, 33, 17, 35, 47, 13, 5, 23, 44])
```

```mermaid
flowchart TD
  A((47))
  B((44))
  C((33))
  D((23))
  E((35))
  F((20))
  G((13))
  H((5))
  I((17))
  J((14))
  K((5))

  A --- B
  A --- C
  B --- D
  B --- E
  C --- F
  C --- G
  D --- H
  D --- I
  E --- J
  E --- K

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class K nullNode;

  linkStyle 9 opacity:0;
```
  
  </template>

</v-switch>

---
transition: fade
---

## 3.3. Đánh giá độ phức tạp

| Thao tác                          | Thời gian xấu nhất          | Thời gian trung bình | Không gian |
|-----------------------------------|------------------------------------------|------------------------|---|
| `swim(k)`                         | $O(\log N)$                              | $O(1)$                 | $O(1)$ |
| `sink(k)`                         | $O(\log N)$                              | $O(\log N)$            | $O(1)$ |
| Chèn (`insert`)                   | $O(\log N)$                              | $O(1)$                 | $O(1)$ |
| Xóa max (`del_max`)               | $O(\log N)$                              | $O(\log N)$            | $O(1)$ | 
| Tìm kiếm phần tử bất kỳ           | $O(N)$                                   | $O(N)$                 | $O(1)$ |
| Xóa phần tử bất kỳ                | $O(N)$ (hoặc $O(\log N)$) | $O(N)$                 | $O(1)$ | 
| Dựng heap tại chỗ (`build_heap`)  | $O(N)$                                   | $O(N)$                 | $O(1)$ |

---
layout: two-cols
layoutClass: gap-8
transition: fade
---

# 4. Giải đề thi các năm cũ

## 4.1. Câu 5 - hk1 - 2022-2023

> **a**. Hãy vẽ cây nhị phân tìm kiếm (loại thường) mà bạn thu được sau khi thêm chuỗi khóa `C B A F G H D E` (theo đúng thứ tự đó) vào một cây nhị phân tìm kiếm rỗng
>
> **b**. Viết thuật toán duyệt cây và in ra các đỉnh theo thứ tự preorder, cho kết quả chạy thuật toán với input là cây kết quả của câu A
>
> **c**. Viết thuật toán duyệt cây để in ra các đỉnh theo thứ tự ngược lại của preorder

::right::

<v-switch>

  <template #1>

```mermaid
flowchart TD
  A((A))
  B((B))
  C((C))
  D((D))
  E((E))
  F((F))
  G((G))
  H((H))
  Null1((12))
  Null2((12))
  Null3((12))

  C --- B
  C --- F
  B --- A
  B --- Null1
  F --- D
  F --- G
  D --- Null2
  D --- E
  G --- Null3
  G --- H

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class Null1,Null2,Null3 nullNode;

  linkStyle 3,6,8 opacity:0;

  class B,A,F,G,H,D,E nullNode;

  linkStyle 0,1,2,4,5,7,9 opacity:0;
```

  </template>

  <template #2>

```mermaid
flowchart TD
  A((A))
  B((B))
  C((C))
  D((D))
  E((E))
  F((F))
  G((G))
  H((H))
  Null1((12))
  Null2((12))
  Null3((12))

  C --- B
  C --- F
  B --- A
  B --- Null1
  F --- D
  F --- G
  D --- Null2
  D --- E
  G --- Null3
  G --- H

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class Null1,Null2,Null3 nullNode;

  linkStyle 3,6,8 opacity:0;

  class A,F,G,H,D,E nullNode;

  linkStyle 1,2,4,5,7,9 opacity:0;
```

  </template>

  <template #3>

```mermaid
flowchart TD
  A((A))
  B((B))
  C((C))
  D((D))
  E((E))
  F((F))
  G((G))
  H((H))
  Null1((12))
  Null2((12))
  Null3((12))

  C --- B
  C --- F
  B --- A
  B --- Null1
  F --- D
  F --- G
  D --- Null2
  D --- E
  G --- Null3
  G --- H

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class Null1,Null2,Null3 nullNode;

  linkStyle 3,6,8 opacity:0;

  class F,G,H,D,E nullNode;

  linkStyle 1,4,5,7,9 opacity:0;
```

  </template>

  <template #4>

```mermaid
flowchart TD
  A((A))
  B((B))
  C((C))
  D((D))
  E((E))
  F((F))
  G((G))
  H((H))
  Null1((12))
  Null2((12))
  Null3((12))

  C --- B
  C --- F
  B --- A
  B --- Null1
  F --- D
  F --- G
  D --- Null2
  D --- E
  G --- Null3
  G --- H

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class Null1,Null2,Null3 nullNode;

  linkStyle 3,6,8 opacity:0;

  class G,H,D,E nullNode;

  linkStyle 4,5,7,9 opacity:0;
```

  </template>

  <template #5>

```mermaid
flowchart TD
  A((A))
  B((B))
  C((C))
  D((D))
  E((E))
  F((F))
  G((G))
  H((H))
  Null1((12))
  Null2((12))
  Null3((12))

  C --- B
  C --- F
  B --- A
  B --- Null1
  F --- D
  F --- G
  D --- Null2
  D --- E
  G --- Null3
  G --- H

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class Null1,Null2,Null3 nullNode;

  linkStyle 3,6,8 opacity:0;

  class H,D,E nullNode;

  linkStyle 4,7,9 opacity:0;
```

  </template>

  <template #6>

```mermaid
flowchart TD
  A((A))
  B((B))
  C((C))
  D((D))
  E((E))
  F((F))
  G((G))
  H((H))
  Null1((12))
  Null2((12))
  Null3((12))

  C --- B
  C --- F
  B --- A
  B --- Null1
  F --- D
  F --- G
  D --- Null2
  D --- E
  G --- Null3
  G --- H

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class Null1,Null2,Null3 nullNode;

  linkStyle 3,6,8 opacity:0;

  class D,E nullNode;

  linkStyle 4,7 opacity:0;
```

  </template>

  <template #7>

```mermaid
flowchart TD
  A((A))
  B((B))
  C((C))
  D((D))
  E((E))
  F((F))
  G((G))
  H((H))
  Null1((12))
  Null2((12))
  Null3((12))

  C --- B
  C --- F
  B --- A
  B --- Null1
  F --- D
  F --- G
  D --- Null2
  D --- E
  G --- Null3
  G --- H

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class Null1,Null2,Null3 nullNode;

  linkStyle 3,6,8 opacity:0;

  class E nullNode;

  linkStyle 7 opacity:0;
```

  </template>

  <template #8>

```mermaid
flowchart TD
  A((A))
  B((B))
  C((C))
  D((D))
  E((E))
  F((F))
  G((G))
  H((H))
  Null1((12))
  Null2((12))
  Null3((12))

  C --- B
  C --- F
  B --- A
  B --- Null1
  F --- D
  F --- G
  D --- Null2
  D --- E
  G --- Null3
  G --- H

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class Null1,Null2,Null3 nullNode;

  linkStyle 3,6,8 opacity:0;
```

  </template>

  <template #9>

```mermaid
flowchart TD
  A((A))
  B((B))
  C((C))
  D((D))
  E((E))
  F((F))
  G((G))
  H((H))
  Null1((12))
  Null2((12))
  Null3((12))

  C --- B
  C --- F
  B --- A
  B --- Null1
  F --- D
  F --- G
  D --- Null2
  D --- E
  G --- Null3
  G --- H

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class Null1,Null2,Null3 nullNode;

  linkStyle 3,6,8 opacity:0;
```

```
preorder(node)
  if node == null then return
  print(node.key, " ")
  preorder(node.left_child)
  preorder(node.right_child)
```

```
C B A F D E G H
```

  </template>

  <template #10>

```mermaid
flowchart TD
  A((A))
  B((B))
  C((C))
  D((D))
  E((E))
  F((F))
  G((G))
  H((H))
  Null1((12))
  Null2((12))
  Null3((12))

  C --- B
  C --- F
  B --- A
  B --- Null1
  F --- D
  F --- G
  D --- Null2
  D --- E
  G --- Null3
  G --- H

  classDef nullNode opacity:0;
  classDef redNode fill:#fee2e2,stroke:#b91c1c,stroke-width:3px,color:#7f1d1d
  classDef greenNode fill:#dcfce7,stroke:#15803d,stroke-width:3px,color:#14532d
  classDef blueNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
  classDef yellowNode fill:#fef08a,stroke:#ca8a04,stroke-width:3px,color:#000
  classDef ghostNode fill:none,stroke:#999,stroke-dasharray:3 3,color:#777,font-size:12px

  class Null1,Null2,Null3 nullNode;

  linkStyle 3,6,8 opacity:0;
```

```
reverse_preorder(node)
  if node == null then return
  reverse_preorder(node.right_child)
  reverse_preorder(node.left_child)
  print(node.key, " ")
```

```
H G E D F A B C
```

  </template>

</v-switch>

---
layout: two-cols
layoutClass: gap-8
transition: fade
---

# 4. Giải đề thi các năm cũ

## 4.2. Câu 1 - hk1 - 2022-2023

> Hãy tính độ phức tạp của đoạn code sau theo n đối với số lần truy nhập mảng trong trường hợp tồi nhất và tốt nhất.
> <br/>
> <br/>
> Giải thích kết quả.
> ```cpp
> for (int k = 1; 2*k <= n; ) {
>   int j = 2*k;
>   if ((j < n) && (a[j] < a[j+1])) j++;
>   if (a[k] >= a[j]) break;
>   int temp = a[k]; a[k] = a[j]; a[j] = temp;
>   k = j;
> }
> ```

::right::

<div v-click>

### Trường hợp tốt nhất

- Nút đang xét đã đảm bảo tính chất max-heap, lớn hơn cả 2 nút con của nó
- Số lần truy cập mảng `a` là $4$ lần với $n \ge 3$
- Độ phức tạp tốt nhất là $O(1)$

### Trường hợp xấu nhất

- Nút hiện tại nhỏ hơn tất cả các nút trên trường đi từ nó tới nút lá mà nó cần được đưa xuống
- Cây có độ cao là $\log n$ nên vòng lặp chạy tối đa $\log n$ lần. Mỗi vòng lặp truy cập mảng `a` $8$ lần
- Số lần truy cập mảng là $8 \times \log n$
- Độ phức tạp xấu nhất là $O(\log n)$

</div>
