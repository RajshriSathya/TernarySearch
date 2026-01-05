*What is Ternary Search?
Ternary Search is a searching algorithm that works on a sorted array. It divides the array into three parts and checks two middle elements to decide where the target lies.

*How Ternary Search Works
1.Set two pointers left and right.
2.Calculate two middle positions mid1 and mid2.
3.Compare the target with arr[mid1] and arr[mid2].
4.If found → return the index.
5.Otherwise, search in one of the three parts.
6.Repeat until the element is found or the range ends.


