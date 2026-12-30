Date: 2026 October, 11
#### Key terms
* **Sorting Key**: tells you what data type is being sorted
### Selection Sort
Method: Search the array for the largest item, then move it to the end of the array. Then reiterate by searching through the array n - 1, with n being the size of the array (thus not including the largest sorted item at the end). Reiterate until you reach the first position of the array.

 Comparisons: O(*n^2*)
 Data moves: O(*n*)

Use cases: When data moves are costly but comparisons are not (i.e. an item is lengthy (a long string), but the sort key is short).

### Bubble Sort
Method: Compares adjacent items and exchanges them if they are out of order. The largest item bubbles to the the end of the array. The next iteration considers the first n-1 items of the array. The second largest item bubbles to the n-1 position. You could terminate the process if no exchanges occur during a pass. 

Worst Case: O(n^2)
Best Case: O(n) (no exchanges occur)

### Insertion Sort

### Merge Sort

### Quick Sort

### Radix Sort

### Comparing Algorithms