After TeaVM have all of the optimizations performed, it should convert program out of SSA form,
because it is hard to express phi functions in JavaScript code.
We both eliminate phis and do register allocation in one pass.
JavaScript doesn't have real "registers", as a phisycal CPU does.
But as in SSA it can be a lot of variables, we should try to reduce the number of the variables.
A significant part of register allocation algorithm is used for this purpose.
This part includes liveness analysis, interference graph building and graph coloring.
We use a slightly modified version of graph coloring with an additional phases
of inserting copies, bulding phi congruence classes and eliminating redundant copies.

First, we insert copies of variables before passing them to a phi function.
The following code:

```
$0:
    x = ?
    y = ?
    if C then goto $1 else goto $2
$1:
    goto $2
$2:
    z = phi(x:$1, y:$0)
    print z
    print x
```

becomes

```
$0:
    x = ?
    y = ?
    if X then goto $1 else goto $0'
$1:
    x' = x
    goto $2
$0':
    y' = y
    goto $2
$2:
    z = phi(x':$1, y':$0')
    print z
    print x
```

Notice, that sometimes we need to create additional basic blocks.
This happens when we deal with conditional jumps, which follow to a phi function.
In this case we should copy variables separately along each execution path.

Then we build interference graph and then compute phi congruence classes as decribed in
[Translating Out of Static Single Assignment Form](http://www.tjhsst.edu/~rlatimer/papers/sreedharTranslatingOutOfStaticSingleAssignmentForm.pdf)
by Vugranam C. Sreedhar et al.
In the example above we have the following congruence classes:
*X = {x}, Y = {y}, Z = {z, x', y'}, Q = {q}*.

Now we can do greedy graph coloring with one little exception:
nodes belonging to one phi congruence class must be of the same color.

Before coloring we can eliminate copies that we made at the first step.
Removing a copy we must merge its node with the original node.
A resulting node inherits all edges of both merged nodes.
Also congruence classes of both nodes must be merged.
After such removal and class joining we should not have two adjacent nodes
in the same congruence class.
So removal is possible if it does not violate this condition.

Let apply reduntant copy elimination to our example above.
We have the following graph:

![Interference graph](https://dl.dropboxusercontent.com/u/29478938/interference-graph.png)

In this graph nodes of the same color belong to the same phi congruence class.
If we remove *x'* variable, we join *X* (red) and *Z* (yellow) congruence classes.
Nodes *x* and *y* are both in this new class and they are adjacent.
Therefore, we can't eliminate *x'* copy.

In contrast, let us remove *y'* variable.
We merge *Z* (yellow) and *Y* (blue) congruence classes.
*y* and *x* nodes become adjacent, but they belong to different classes, so removal is possible.

Now we apply coloring and get the following graph.

![Colored graph](https://dl.dropboxusercontent.com/u/29478938/colored-graph.png)

Nodes *x'*, *y* and *z* have the same color as they are in the same phi congruence class.
Finally, we may rewrite our example the following way:

```
$0:
    red = ?
    yellow = ?
    if X then goto $1 else goto $0'
$1:
    yellow = red
    goto $2
$0':
    goto $2
$2:
    print yellow
    print red
```

But for now we don't rename variables, as we need our initial SSA information
for the following phase.