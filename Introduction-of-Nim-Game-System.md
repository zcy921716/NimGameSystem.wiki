# Nim Game System
Application of [**Sprague–Grundy theorem(SG theorem)**](https://en.wikipedia.org/wiki/Sprague%E2%80%93Grundy_theorem)

## Introduction
The project is the second assignment of Programming and Software Development(COMP90041) Semester 1, 2018. 
The main challenge of the project is how to implement a **AI with victory guaranteed strategy in advanced Nim Game**.
Here I will briefly introduce how I apply SG theorm on this problem.

## Advanced Nim Game
There are multiple variants of [Nim Game](https://en.wikipedia.org/wiki/Nim).
In this project, the advanced Nim Game is defined as following(cited from the [instruction document](https://github.com/zcy921716/NimGameSystem/blob/master/projectC(1).pdf)):
>The rules of the advanced Nim game are as follows. The major rule in this advanced Nim game is that a player is only allowed to remove 1 stone or 2 adjacent stones in each move. Here, adjacent stones are stones who are neighbors to each other. Hence, the upper bound of stones to be removed is always 2. However, the requirement on the adjacent stones makes the position of the stones matters, i.e., removing the same number of stones at diﬀerent positions may produce diﬀerent game states, while in the original Nim game stones are conceptually the same, i.e., removing the same number of stones always produces the same game states. For example, given 5 stones represented as < ∗∗∗∗∗ >, 
>*  in the original Nim game removing 2 stones will always produce the state < ∗∗∗ >
>*  in the advanced Nim game, depending on which stones are removed, removing 2 stones produces multiple states. In the following example, note that state 2 diﬀers from state 3 because in state 2 the ﬁrst two remained stones cannot be removed in a single move since they are not adjacent while in state 3 the ﬁrst two remained stones can be removed in a single move.
>  *  removing the ﬁrst and the second, results to < ××∗∗∗ >