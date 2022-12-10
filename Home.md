![Jump Search in Java](https://www.hackerheap.com/wp-content/uploads/2020/08/JumpSearch_Algorithm-960x593.png)

Jump search algorithm is used for searching an element in a sorted array. The jump search or block search searches an element into a sorted array by skipping/jumping ahead by a fixed number of elements in each step. In this way, jump search checks fewer elements than linear search.
Jump search algorithm performs better than linear search but not better than binary search, and this works only on sorted arrays.

**Contents:**
* [How does Jump Search work?](https://github.com/alla5149/alevelOnl3/wiki#how-does-jump-search-work)
* [Complexity](https://github.com/alla5149/alevelOnl3/wiki#complexity)
* [Implementing Jump Search in Java](https://github.com/alla5149/alevelOnl3/wiki#implementing-jump-search-in-java)

# How does Jump Search work?

Let us understand with an example. We have elements 5, 10, 15, 20, 25, 30, 35, 40, 45 and we are searching for element 30. In our example, the array is sorted so we can skip it.

Calculate the block size to jump i.e √9 = 3. So we will traverse the given sorted array and skip 3 elements each time. At each step, we will compare the current element value with the search element. If the current element is less than the search element, continue jumping to the next block. If the current element is greater than the search element then perform a linear search from the previous step element to the current step element.

In our example, we started searching for element 30 from index 0 and jumped to index 3 and then to index 6. When we found that the current element at index 6 is 35 and it is greater than the current value of 30. So we start searching element from the previous index (3) to the current index (6).

Therefore, in order for this algorithm to work, it is necessary:

* Sort the array if not sorted already.
* Calculate block size to jump. Generally, it is the square root of array length.
* Traverse the sorted array and jump elements based on calculated block size.
* Perform linear search when the current value is greater than the given value.
* Return the index of the element once a match is found.

Here’s a visual representation of how Jump Search works:
![Visual jump search in java](https://stackabuse.s3.amazonaws.com/media/jump-search-in-java-1.gif)

## Complexity

**Complexity**

* Worst case time complexity: O(√N)
* Average case time complexity: O(√N)
* Best case time complexity: O(1)
* Space complexity: O(1)

![Complexity](https://media.codenza.app/2018/05/Searching-Algorithms.png)

**Time Complexity**

**Worst-Case**

The worst-case occurs when we do n/m jumps, and the last value we checked is greater than the element we are searching for, and m-1 comparisons are performed for linear search. The worst-case time complexity is O(√n).

**Average Case**

The jump sort algorithm runs n/m times where n is the number of elements, and m is the block size. Linear search requires m-1 comparisons making the total time expression n/m + m-1. The most optimal value of m minimizing the time expression is √n, making the time complexity n/√n + √n, i.e. √n. The time complexity of the Jump Search Algorithm is O(√n).

**Best Case**

The best-case time complexity is O(1). It occurs when the element to be searched is the first element present inside the array.

**Space Complexity**

This algorithm’s space complexity is O(1) because it doesn’t require any data structure other than temporary variables.

### Implementing Jump Search in Java

The classic implementation of a Jump search in Java is as follows:
* declaring and initializing the sorted array arr and search element ele.
* calculating the length of the array and assigning it to variable n.
* calculating the block/step size to jump and assigning it to variable step.
* defining the jumpSearch() function that accepts an array, search element, array length, and step as a parameter. It returns the index of the element if a match is found; else return -1.
* storing the previous step in variable prev.
* traversing the array till the current element is less than the given element.
* traversing the array using a linear search algorithm from the prev index element to the given element, we will return the index of the element if we find a match; else return -1.

```
public class JumpSearchAlgorithm {

  public static void main(String[] args) {
    int[] arr = {5, 10, 15, 20, 25, 30, 35, 40, 45};
    int ele = 30;

    int foundIndex = jumpSearch(arr, ele);
    System.out.println(foundIndex > 0 ? "Found at index : " + foundIndex : "Element Not Found");
  }

  public static int jumpSearch(int[] arr, int ele) {

    int prev = 0;
    int n = arr.length;
    int step = (int) Math.floor(Math.sqrt(n));

    //loop until current element is less than the given search element
    while (arr[Math.min(step, n) - 1] < ele) {
      prev = step;
      step += (int) Math.floor(Math.sqrt(n));
      if (prev >= n) return -1;
    }

    //perform linear search prev index element to given element
    while (arr[prev] < ele) {
      prev++;
      if (prev == Math.min(step, n)) return -1;
    }

    // Return index if element is found
    if (arr[prev] == ele) return prev;

    return -1;
  }
}

```

In addition to the classic implementation, there are two approaches that you can take, without a real "winner" between these two - the iterative and recursive implementation. Choosing between these two is up to you and unless you're working on insanely huge datasets, there shouldn't be a difference in performance. Recursion leads to higher processor/memory space usage but is typically cleaner to read and write.

Then again, if you're working on really big datasets, you'd probably use a more efficient, optimized search algorithms.

**Iterative Implementation**
```
public static int jumpSearch(int[] arrayToSearch, int element) {
    int blockSize = (int) Math.floor(Math.sqrt(arrayToSearch.length));

    int currentLastIndex = blockSize-1;
    
    // Jump to next block as long as target element is > currentLastIndex
    // and the array end has not been reached
    while (currentLastIndex < arrayToSearch.length && element > arrayToSearch[currentLastIndex]) {
        currentLastIndex += blockSize;
    }

    // Find accurate position of target element using Linear Search
    for (int currentSearchIndex = currentLastIndex - blockSize + 1;
         currentSearchIndex <= currentLastIndex && currentSearchIndex < arrayToSearch.length; currentSearchIndex++) {
        if (element == arrayToSearch[currentSearchIndex]) {
            return currentSearchIndex;
        }
    }
    // Target element not found. Return negative integer as element position.
    return -1;
}

```
First off, we've calculated the block size. Generally, a square root of the array's length is a good size to choose. This is further explained in the Big-O Analysis section. Searching through a block like this, in the end, will also be cheap for an algorithm like Linear Search.

Since the array is sorted, if our target element's value is greater than the value of the current element, then the target element surely cannot be inside the current block. So we jump to the next block and compare the target element with the new block’s last index element value.

> This jump is repeated until the block that contains the target element is found.

If the target element is no longer greater than the value of the last element in a block, then it has to be inside the block if it exists at all.
So we will find the accurate position of the target element using Linear Search

**Recursive Implementation**

```
public static int jumpSearchInit(int[] arrayToSearch, int element) {
    int blockSize = (int) Math.sqrt(arrayToSearch.length);

    // Hold the last index of the current block
    int currentLastIndex = blockSize-1;

    return jumpSearch(arrayToSearch, element, blockSize, currentLastIndex);
}

public static int jumpSearch(int[] arrayToSearch, int element, int blockSize, int currentLastIndex) {
    if (currentLastIndex < arrayToSearch.length && element > arrayToSearch[currentLastIndex]) {
        currentLastIndex += blockSize;
        // Make recursive call to jumpSearch method
        return jumpSearch(arrayToSearch, element, blockSize, currentLastIndex);
    } else {
        // Find accurate position of target element using linear search
        for (int currentSearchIndex = currentLastIndex - blockSize + 1;currentSearchIndex <= currentLastIndex && currentSearchIndex < arrayToSearch.length; currentSearchIndex++) {
            if (element == arrayToSearch[currentSearchIndex]) {
                return currentSearchIndex;
            }
        }
    }
    // Target element not found. Return negative integer as element position.
    return -1;
}

```
Recursively performing a Jump Search works in the same way. We just call the method recursively instead of having a while loop.

We need the use of an initializer method to make some initial calculations. Namely, the optimum block size and the last index of the very first block.
Thereafter, for as long as our target element is greater than the current block’s last index element value, we recursively call Jump Search method passing the parameters of the subsequent block to it.

>This recursion ends once the block containing the target element was found, or if the array end was reached eventually
In case such a target block was found, we perform a Linear Search on it to find the position of the target element.


