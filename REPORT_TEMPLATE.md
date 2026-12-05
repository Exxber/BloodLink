# CPSC 335 Final Project Report

Export this file as a PDF named `Report_<Theme>_<LastName1>_<LastName2>.pdf` and submit it on Canvas.

## 1. Team and project
- Project option: BloodLink
- Student A (Parts 1, 2, 3, 7): Bryan Vargas
- Student B (Parts 4, 5, 6): Brian Diaz
- Why we chose this project (2-3 sentences): - Why we chose this project: We found this project interesting
  because we wanted to build on the same sense of urgency from
  our previous food donation project. We believe that distributing
  blood units efficiently is especially important because it
  reflects a real-world problem where time and resources can
  directly affect patients.

## 2. Links
- Live app (Streamlit Community Cloud): https://bloodlink-group7-cpsc335.streamlit.app/
- GitHub repository: https://github.com/Bdiaz60/BloodLink.git

## 3. Self-check result
All eight algorithm parts passed the self-check.
No banned built-in shortcuts were detected.

![alt text](image.png)

## 4. Big-O table
| Part | Function | Time complexity | One sentence: why |
|---|---|---|---|
| 1 | build_index | O(n) expected | Passes over n once and indexing is constant leaving us with O(n). n = blood units |
| 2 | merge_sort | O(n log n) | The list is divided in half and merged at each recursion level. |
| 2 | lower_bound | O(log n) | Binary search cuts the search space in half each iteration. |
| 3 | MinHeap.push / pop | O(log n) | Elements move up or down the binary heap. |
| 4 | greedy_select | O(n log n) | Items are sorted by value per cooler slot and selected in order. |
| 5 | dp_select | O(n * C) | Every item is evaluated at every possible cooler capacity. |
| 6 | bfs_reachable | O(V + E) | Each reachable vertex and its edges are examined. |
| 6 | dijkstra | O((V + E) log V) | A min-heap is used to process the shortest known distances. |
| 6 | mst_kruskal | O(V + E log E) | Edges are sorted and added without creating cycles. |
| 7 | kmp_search | O(n + m) | A failure table is built before scanning the text. |
| 8 | tour_brute_force | O(n * n!) | Every possible route is generated and evaluated. |
| 8 | tour_heuristic | O(n^2 + k * n^3) | Nearest neighbor builds a route and repeated 2-opt passes improve it. |

Variables:
- n = number of items, stops, or text characters
- C = cooler capacity
- V = number of vertices
- E = number of edges
- m = length of the search pattern
- k = number of 2-opt passes

## 5. Doubling test (Speed report tab)
Run the doubling test for TWO functions. For each, paste the table (or a screenshot) and answer:
- What ratio do you see when n doubles?
- Does it match your Big-O? If not, why might that be?
  - merger_sort
  ![merge_sort doubling test](images/merge_sort_doubling.png)
    - Doubling n, seems to give us a close to a consitant ration of 2.
    - Yes this matches our Big-0 because the ratio shows that it is not quadradic and the graph shows that the line is near nlog or somewhat linear.
  - kmp search
  ![kmp_search doubling test](images/kmp_search_doubling.png)
    - The ratio for KMP search slowly increases as n continues to double.
    - This is consistant with our Big-O because as the size of the text doubles, it nearly doubles the time that it takes.

## 6. Greedy vs dynamic programming
Using your app, describe one setting where greedy loses to DP. Give the numbers from both, and explain in your own words why greedy's choice was worse.

## 7. The NP-hard part
- Up to how many stops does brute force finish in under 5 seconds on your laptop?
- In one example, how far was the heuristic from the exact answer?
- In 2-3 sentences: why can't we use brute force for 50 stops?

## 8. Limitations
Two limitations of your app or of the simulated data.

## 9. Contributions

### Bryan Vargas - Student A

I created the git repository and worked on the merge sort, 
lowerbound and the MinHeap so that they could be used in 
Dijkastra, greedy selection, and Kruskal. Then I worked on 
build index and kmp search. Along the process I used the 
provided self check file to test that my impementations passed. 

### Brian Diaz - Student B

I worked on the greedy, dynamic programming, and
graph algorithm portions of BloodLink with AI-assisted
implementation support. I tested the algorithms using
the provided self-check, collected performance results,
and deployed the application using Streamlit Community
Cloud.
