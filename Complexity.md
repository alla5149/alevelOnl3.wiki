**Complexity**

* Worst case time complexity: O(√N)
* Average case time complexity: O(√N)
* Best case time complexity: O(1)
* Space complexity: O(1)

![Complexity](https://files.codingninjas.in/article_images/time-space-complexity-of-searching-algorithms-0-1644738992.jpg)

**Time Complexity**

**Worst-Case**

The worst-case occurs when we do n/m jumps, and the last value we checked is greater than the element we are searching for, and m-1 comparisons are performed for linear search. The worst-case time complexity is O(√n).

**Average Case**

The jump sort algorithm runs n/m times where n is the number of elements, and m is the block size. Linear search requires m-1 comparisons making the total time expression n/m + m-1. The most optimal value of m minimizing the time expression is √n, making the time complexity n/√n + √n, i.e. √n. The time complexity of the Jump Search Algorithm is O(√n).

**Best Case**

The best-case time complexity is O(1). It occurs when the element to be searched is the first element present inside the array.

**Space Complexity**

This algorithm’s space complexity is O(1) because it doesn’t require any data structure other than temporary variables.