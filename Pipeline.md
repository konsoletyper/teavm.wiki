![Pipeline](https://dl.dropboxusercontent.com/u/29478938/TeaVM-pipeline.png)

# Parser

Parser gets `.class` files and produces intermediate representation, so called *model*. TeaVM uses [SSA form](http://en.wikipedia.org/wiki/SSA_form) to represent code. It uses standard algorithm to build SSA, based on [dominators](http://en.wikipedia.org/wiki/Dominator_(graph_theory)) and dominator frontiers. The algorithm description is available in the [paper by R. Cytron et al](http://www.cs.cmu.edu/afs/cs/academic/class/15745-s07/www/papers/cytron-efficientSSA.pdf). The TeaVM implementation does not try to reduce the number of phi functions, relying on further stages of pipeline.