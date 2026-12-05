# CPSC 335 Final Project Report

Export this file as a PDF named `Report_<Theme>_<LastName1>_<LastName2>.pdf` and submit it on Canvas.

## 1. Team and project
- Project option: BloodLink
- Student A (Parts 1, 2, 3, 7): Bryan Vargas
- Student B (Parts 4, 5, 6): Brian Diaz
- Why we chose this project (2-3 sentences): We found this project interesting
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
| 7 | kmp_search | O(n + m) | A failure table is built before scanning the text once. |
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
  - merge_sort
  ![merge_sort doubling test](images/merge_sort_doubling.png)
    - Doubling n, seems to give us a close to a consistent ratio of 2.
    - Yes this matches our Big-O because the ratio shows that it is not quadratic and the graph shows that the line is near nlog or somewhat linear.
  - kmp search
  ![kmp_search doubling test](images/kmp_search_doubling.png)
    - The ratio for KMP search shows a ratio close to 2, which indicates that as n doubles it takes twice as long to go through the text. 
    - This is consistent with our Big-O because as the size of the text doubles, it nearly doubles the time that it takes.

## 6. Greedy vs dynamic programming
Using your app, describe one setting where greedy loses to DP. Give the numbers from both, and explain in your own words why greedy's choice was worse.

| cooler space: 13 | candidates to consider: 13 |
| Method | Units chosen | Slots used | Patients helped |
|---|---|---:|---:|
| Greedy | BU-28077, BU-66155, BU-96787 | 12 of 13 | 53 |
| DP | BU-66155, BU-96787, BU-23434 , BU-62030 | 13 of 13 | 57 |

DP helped 4 more patients than Greedy.

Greedy ranks units by patients helped per cooler slot and takes each one that still fits. It takes BU-96787 (2 slots, 10 patients), then BU-66155 (5 slots, 23 patients), then BU-28077 (5 slots, 20 patients). That adds up to 12 slots. The cooler is left with 1 slot left, but all remaining candidates are 2 or more. 

The problem is that greedy never goes back. BU-28077 uses 5 slots for 20 patients. DP sees that two 3-slot units, BU-23434 (12 patients) and BU-62030 (12 patients), fill those same slots better: 6 slots for 24 patients. DP checks every capacity for every prefix of the list, so it finds the combination that best fills the 13 slots.


## 7. The NP-hard part
- Up to how many stops does brute force finish in under 5 seconds on your laptop?
  - In my testing brute force with 7 stops took 0.004 seconds, 8 stops took 0.036 seconds, and 9 stops took 0.343 seconds. All were tests were under 5 seconds. 
- In one example, how far was the heuristic from the exact answer?
  - Selected stops: Coastline Hospital, Northridge Community, Lakeside Trauma Center, Pine Grove Clinic, Westview Medical, Harbor Regional, Canyon View Hospital
    - With these selected stops we see that heuristic's route took 85 minutes and brute force took 79 minutes, showing a heuristic being 6 minutes off. However if we use the default selection, we would see that heuristic and brute force are tied, with heuristic finding the same optimal route of 98 minutes.
- In 2-3 sentences: why can't we use brute force for 50 stops?
    - We can't use brute force for 50 stops because brute force would need to check 50!, which is a very large number. In order to process all the routes it would take too long to even be useful.

## 8. Limitations
Two limitations of your app or of the simulated data.
1. A limitation in our simulated data is that times for routes never change. In a real world exercise, route times can be affected by traffic. 
2. Another limitation is that in packing a courier's cooler, we only look at cooler slots and patients helped while ignoring blood type to check for compatibility or whether the hospital might actually need it. 

## 9. Contributions

### Bryan Vargas - Student A

I created the git repository and worked on the merge sort, 
lowerbound and the MinHeap so that they could be used in 
Dijkstra, greedy selection, and Kruskal. Then I worked on 
build index and kmp search. Along the process I used the 
provided self check file to test that my impementations passed. 

### Brian Diaz - Student B

I worked on the greedy, dynamic programming, and
graph algorithm portions of BloodLink with AI-assisted
implementation support. I tested the algorithms using
the provided self-check, collected performance results,
and deployed the application using Streamlit Community
Cloud.
