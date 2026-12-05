# CPSC 335 Final Project Report

Export this file as a PDF named `Report_<Theme>_<LastName1>_<LastName2>.pdf` and submit it on Canvas.

## 1. Team and project
- Project option: GridRestore / ShipSmart / BloodLink
- Student A (Parts 1, 2, 3, 7): Bryan Vargas
- Student B (Parts 4, 5, 6): Brian Diaz
- Why we chose this project (2-3 sentences): We decided on this project because we thought it was the most interesting. We liked the idea of working on a medical related topic. 

## 2. Links
- Live app (Streamlit Community Cloud): https://bloodlink-7waqdm3tjawgr8yfmvrhapp.streamlit.app/
- GitHub repository: https://github.com/Exxber/BloodLink

## 3. Self-check result
Paste a screenshot of `python check_project.py` (the summary lines).

## 4. Big-O table
| Part | Function | Time complexity | One sentence: why |
|---|---|---|---|
| 1 | build_index | O(n) | Passes over n once and indexing is constant leaving us with O(n). n = blood units |
| 2 | merge_sort | O(nlogn) | Repeatedly splitting a list costs logn and merging all elements back costs O(n). n = blood units |
| 2 | lower_bound | O(logn) | |
| 3 | MinHeap.push / pop | O(logn) | |
| 4 | greedy_select | | |
| 5 | dp_select | | |
| 6 | bfs_reachable | | |
| 6 | dijkstra | | |
| 6 | mst_kruskal | | |
| 7 | kmp_search | O(n + m) | |
| 8 | tour_brute_force | | |
| 8 | tour_heuristic | | |

## 5. Doubling test (Speed report tab)
Run the doubling test for TWO functions. For each, paste the table (or a screenshot) and answer:
- What ratio do you see when n doubles?
- Does it match your Big-O? If not, why might that be?
-   merger_sort
-     Doubling n, seems to give us a close to a consitant ration of 2.
-     Yes this matches our Big-0 because the ratio shows that it is not quadradic and the graph shows that the line is near nlog or somewhat linear.
-   kmp search
-     The ratio for KMP search slowly increases as n continues to double.
-     This is consistant with our Big-O because as the size of the text doubles, it nearly doubles the time that it takes.

## 6. Greedy vs dynamic programming
Using your app, describe one setting where greedy loses to DP. Give the numbers from both, and explain in your own words why greedy's choice was worse.

## 7. The NP-hard part
- Up to how many stops does brute force finish in under 5 seconds on your laptop?
- In one example, how far was the heuristic from the exact answer?
- In 2-3 sentences: why can't we use brute force for 50 stops?

## 8. Limitations
Two limitations of your app or of the simulated data.

## 9. Contributions
Each student writes 2-3 sentences on what they built and tested.
| Name | Statement |
|---|---|
| Bryan Vargas | I worked on Student A resposibilities which includes parts 1,2,3, and 7. I also worked on parts 2, 3, 4, and 5. |
| Brian Diaz |---|

