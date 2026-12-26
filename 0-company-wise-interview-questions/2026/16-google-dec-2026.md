
# Recent Google DS & Algo Round Interview Questions: Dec 2026

 This list has DSA questions for software engineer as well as FDE role.

### 1. Fewest Moves to Send a Message to Every Signal Tower

A tower can pass a message to a connected tower that isn't stronger, or relay it two cables away in one move when the strengths allow it. Return the fewest moves needed to reach every tower, or -1 for a tower that can't be reached.

https://codezym.com/question/510-signal-tower-relay-moves

### 2. Guess the Password From Three-Letter Hints

Each hint is three letters that appear in the password in that order, though not always side by side, and no letter repeats. Return the password if exactly one fits the length and all the hints, otherwise return an empty string.

https://codezym.com/question/511-guess-password-letter-hints

### 3. Primes That Stay Prime as Last Digits Are Removed

A trim prime stays prime as you remove its last digits one at a time, like 3797, 379, 37 and 3. Check whether a number is a trim prime, and list all trim primes up to a limit so large that you can't test every number.

https://codezym.com/question/512-trim-primes

### 4. Reach the Target Layout of Robots in a Narrow Corridor

L robots move only left and R robots move only right, one cell at a time and only into empty cells. Return true if the current layout can be turned into the target layout.

https://codezym.com/question/513-reach-target-robot-layout

### 5. Find a Failing Pair of Tests Using Range Checks

Some pairs of tests fail only when they run together. Using range checks that say whether a range contains a failing pair, find the pair [a, b] with the smallest b, then the largest a, in O(log n) checks.

https://codezym.com/question/509-find-failing-test-pair

### 6. Design Logger System With Message Timestamps

Build a logger for a stream of timestamped messages. Print a message only if the same message wasn't printed in the previous 10 seconds. Several messages can arrive at the same timestamp.

https://codezym.com/question/187-design-logger-system-message-timestamps

### 7. Route Handler Matching

Store parameterized route patterns and match incoming URLs. Prefer the match with more static segments, then the route registered earlier.

https://codezym.com/question/410-route-handler-matching

### 8. Winning Dice Combinations

Count the face pairs where die A shows a higher value than die B. The follow-up compares many dice and returns the index of the one with the most total wins against all the others.

https://codezym.com/question/514-winning-dice-combinations

### 9. Minimum Extra Plays for Radio Bingo

To win, a listener must hear the songs on their card in order, with other songs allowed in between. Return the fewest extra plays the DJ must insert into the playlist for the listener to win.

https://codezym.com/question/515-radio-bingo-extra-plays

### 10. Maximum Number of Nested Frames

A frame fits inside another only if both its width and height are strictly smaller. Find the most frames that can be nested in one chain, first without rotation and then when each frame can be turned by 90°.

https://codezym.com/question/516-max-nested-frames

### 11. Find Points Within a Given Radius

You have a fixed radius and a list of up to 2 million points. Preprocess the points once, then for each query center quickly return every point that lies inside or on the circle.

https://codezym.com/question/517-points-within-radius

### 12. Minimum Fuel Station Visits and Roads

A car starts with p kg of fuel, uses 1 kg per road and is reset to p kg at every city with a station. Find the route with the fewest station visits and, if there is a tie, the fewest roads.

https://codezym.com/question/518-min-stations-and-roads

### 13. Missing Hotel Room Rates

Each night copies the previous night's rate (P), copies the next night's rate (N) or is closed (C), and only the nights just outside the range have confirmed rates. Count the open nights whose rate can't be found.

https://codezym.com/question/519-missing-hotel-room-rates

### 14. Find a Valid Binary Tree Root

Find the smallest node that can be the root of a cycle-free graph so that every node has at most two children. Follow-ups add alternating black and white levels, a disconnected graph and a three-color cycle.

https://codezym.com/question/520-valid-binary-tree-root

### 15. Transmission Path with Maximum Efficiency

A path's efficiency is the product of the efficiencies of its lines. Return the most efficient path from source to destination; on a tie, prefer fewer lines and then smaller node numbers.

https://codezym.com/question/521-maximum-efficiency-path

### 16. Lakes Enclosed by Islands

Return the size of the island that contains a given land cell. The follow-up counts the lakes enclosed by that island, which are groups of connected water cells that don't touch the edge of the grid.

https://codezym.com/question/522-lakes-enclosed-by-islands

### 17. Rat's Safest Land Path

A rat crosses a grid by land, and a path is only as safe as its closest point to the cat. Return the highest safety any path can have, or -1 if no land path exists. The follow-up has several cats.

https://codezym.com/question/523-rats-safest-land-path

### 18. Count Ways to Reach the Grid Destination

Start at (0, 0) and move one column right each time, staying in the same row or shifting by one row. Count the ways to reach (w - 1, 0), and then only the ways that pass through a given cell (a, b).

https://codezym.com/question/524-count-grid-paths

### 19. Shortest Path Without Being Caught

Return a shortest path for Alice in an unweighted graph, and then every node that lies on any shortest path. The last follow-up checks whether she can pick a shortest path on which Bob can never catch her.

https://codezym.com/question/525-shortest-path-without-being-caught

### 20. Max Rectangle Area Using Given Points

Choose four of the given points as the corners of a rectangle, which may be tilted at any angle. Return the largest possible area, or 0 if no rectangle can be formed.

https://codezym.com/question/526-max-rectangle-area

### 21. Maximum Profit with No Overlapping Intervals

Each job has a start time, an end time and a profit. Choose jobs that don't overlap to earn the highest total profit, where one job may start exactly when another ends.

https://codezym.com/question/527-max-profit-job-scheduling

### 22. Check Array Ranges for Unique Values

Check whether all values in a range of the list are unique. The follow-up answers many ranges in O(1) time each, after preprocessing the list once in O(n) time.

https://codezym.com/question/528-unique-range-queries

### 23. Design Logger Message Printer

Process chronologically ordered log messages and allow each unique message to print at most once during any ten-second window.

https://codezym.com/question/151-design-logger-message-printer

### 24. Minimum Time to Reach All Targets

Signals spread simultaneously from every source through a city grid while blockers stop propagation. Return the earliest time when every target is reached, or -1 if any target is unreachable.

https://codezym.com/question/406-min-time-to-reach-all-targets

### 25. Restore Astronaut Transmission

Expand a compressed transmission where count[section] means the section repeated count times. Sections can be nested, so "2[m2[np]]" becomes "mnpnpmnpnp".

https://codezym.com/question/420-restore-astronaut-transmission

### 26. Help Article Suggestions

Group transitively related help articles, then suggest up to k other articles from the opened article's group. Rank suggestions by helpfulness score, breaking ties by smaller article ID.

https://codezym.com/question/407-help-article-suggestions

### 27. Group Buddy Strings

Group equal-length strings whose consecutive characters have the same cyclic-distance pattern. Preserve duplicates, input order within groups, and the order in which groups first appear.

https://codezym.com/question/408-group-buddy-strings

### 28. Shortest Word Tile Group

Find the shortest continuous group of letter tiles whose letters can be rearranged to form the target word, repeated letters included. Return an empty string if none exists, or the leftmost group on a tie.

https://codezym.com/question/417-min-piano-hand-lifts

### 29. Advertisement Score Delay

Build an advertisement server that returns the highest-scoring eligible ad. After serving an ad, reduce its score by one and prevent it from appearing in two consecutive requests.

https://codezym.com/question/409-advertisement-score-delay

### 30. Alternating Color Binary Tree Nodes

Find every node that can root the graph as a binary tree whose levels alternate between black and white. The follow-up asks for the minimum recolorings needed to make at least one root valid.

https://codezym.com/question/411-alternating-color-binary-tree-nodes

### 31. Longest Repeated Activity Pattern

A machine's activity log is a string in which each letter is one activity. Find the longest continuous pattern that appears at least twice in the log; the two occurrences may overlap.

https://codezym.com/question/419-longest-repeated-activity-pattern

### 32. Subset Sum Equal to K

Decide whether any subset of nums adds up to exactly k, using each element at most once. The empty subset is allowed and has a sum of 0.

https://codezym.com/question/305-subset-sum-equal-to-k

### 33. Maximum Weekend Market Earnings

Choose which markets remain open in a tree of villages. Each open market reduces the earnings of neighboring open markets, so maximize the final total earned by all open markets.

https://codezym.com/question/412-max-weekend-market-earnings

### 34. Minimum Suspension Strength

The strain of a move between two neighboring tiles is the difference between their resistance values. Find the route from the top-left to the bottom-right tile whose largest strain is as small as possible, and return that strain.

https://codezym.com/question/421-minimum-suspension-strength

### 35. Longest Learning Progression

Pick lessons in their original order so that each one is exactly one level harder than the one before it. Return the length of the longest such progression. The follow-up allows a gap of up to maxLevelGap levels.

https://codezym.com/question/413-longest-learning-progression

### 36. Periodic Table Word Ways

Count the different ways to form the whole word by joining chemical element symbols from the list. Symbols may be reused, and matching ignores letter case.

https://codezym.com/question/414-periodic-table-word-ways

### 37. Chess Players Rank

Each result "u,v" means player u defeated player v, and the stronger player always wins. Use direct and indirect results to find which players have an exact rank.

https://codezym.com/question/415-chess-players-rank

### 38. Minimum Piano Hand Lifts

One hand placement can only reach keys that are at most k positions apart. Play all the notes in order and return the fewest hand placements needed, counting the first one.

https://codezym.com/question/416-min-piano-hand-lifts

### 39. Total Number of Ways to Decode a Message

Letters A to Z are encoded as the numbers 1 to 26. Return the number of ways to decode an entire digit string, where a code can't start with 0, so "06" is not valid.

https://codezym.com/question/309-number-of-ways-to-decode-message

### 40. Count String Prefixes on Tree Paths

Each node of a tree holds one letter. For every prefix of string s, count the paths in the tree whose letters spell that prefix, where a path can go up, down, or up and then down.

https://codezym.com/question/137-string-prefix-on-tree-paths

### 41. Most Used Airport Rest Pod

Assign airport reservations to the smallest available rest-pod number, delaying reservations when every pod is occupied. Return the pod that handled the most reservations.

https://codezym.com/question/418-most-used-airport-rest-pod

### 42. Valid Course Order with Prerequisites

Some courses must be completed before others can be taken. Return an order that completes every course, picking the smaller course number first when several are available, or an empty list if the prerequisites form a cycle.

https://codezym.com/question/336-valid-course-order

### 43. Detect First Timed Out Job from Logs

Scan START and END logs in time order and return the id of the first job known to have run longer than timeoutThreshold. A job can time out even before its END log appears.

https://codezym.com/question/138-detect-first-timed-out-job-logs

### 44. Can All Factory Machines Start

Some machines can start only after certain other machines are already running. Return true if every machine can be started, or false if machines wait on one another in a circular chain.

https://codezym.com/question/422-can-all-factory-machines-start

### 45. Count Visible People in Queue with Taller Observer Rule

Each person in a queue can look both left and right. Two people can see each other if everyone standing between them is shorter than at least one of the two. Count how many people each person can see.

https://codezym.com/question/139-count-visible-people-queue-taller

### 46. Maximum Sum Subarray with Equal First and Last Elements

Return the maximum sum of a non-empty contiguous subarray whose first and last elements are equal. A one-element subarray is valid.

https://codezym.com/question/140-maximum-sum-subarray-equal-first-last-elements

### 47. Design a rate limiter

Implement an extensible rate limiter supporting fixed-window and sliding-window counter strategies, each with its own request-counting behavior.

https://codezym.com/question/34-design-rate-limiter

### 48. Maximum Score from Non-Adjacent Tiles

Collect the highest total score from tiles when two neighboring tiles can't both be selected. Solve it for tiles in a straight line and for tiles in a circle, where the first and last tiles are neighbors.

https://codezym.com/question/372-max-score-from-non-adjacent-tiles

### 49. Minimum Strokes to Paint Fence

Paint a fence using one-meter vertical or horizontal brush strokes. Calculate the minimum number of strokes required to cover every plank completely.

https://codezym.com/question/207-minimum-strokes-to-paint-fence

### 50. Longest Constrained Path in Matrix

Find the longest path in a grid, moving up, down, left or right without revisiting a cell. Each new value must be less than or equal to at least one of the last two values on the path.

https://codezym.com/question/141-longest-constrained-path-matrix

### 51. Correctly Arranged Conveyor Segments

Packages with even codes are domestic and packages with odd codes are international. For each requested segment of the belt, check whether the two types alternate from start to end.

https://codezym.com/question/423-arranged-conveyor-systems

### 52. Select Next Word

Each guess scores the number of letters that match the target in the same position. Using the past guesses and scores, choose the next word that leaves the fewest possible targets in the worst case.

https://codezym.com/question/424-select-next-word

### 53. Repeated Characters in Dictionary Words Due To Faulty Keyboard

Stuck keys make some characters repeat more than intended. Given the typed string, return all dictionary words the user may have meant, such as "hello" for "heeellooo".

https://codezym.com/question/142-repeated-characters-dictionary-words-faulty-keyboard

### 54. Detect Squares Rotated along the XY Plane

Design a data structure that supports adding points from the stream and counting how many squares can be formed with a given query point. Unlike the simpler axis-aligned version, the square may be rotated at any angle on the plane.

https://codezym.com/question/143-detect-squares-rotated-xy-plane

### 55. Sum of All Good Arithmetic Sequences

A good sequence has a single element, or neighbors that all increase by 1 or all decrease by 1, like [4, 5, 6]. Return the sum of the sums of all contiguous subarrays that are good sequences.

https://codezym.com/question/144-sum-good-arithmetic-sequences

### 56. Compile Packages with Dependencies in a Multi-Threaded Environment

Compile packages in dependency order using at most a configurable number of worker threads per round. Use lexicographical tie-breaking and return an empty list when the graph contains a cycle.

https://codezym.com/question/145-compile-packages-dependencies

### 57. Equal Sum Subsets with K Changes

Determine whether all values can be divided into two non-empty subsets with equal sums. The follow-up permits changing at most k values by exactly one before partitioning.

https://codezym.com/question/146-equal-sum-subsets-k-changes

### 58. Count Visible Buildings

From a rooftop, a later building is visible if every building between the two is shorter than both. For each building, count how many later buildings can be seen from its rooftop.

https://codezym.com/question/425-count-visible-buildings

### 59. Road Trip Between Cities

Cities are connected by two-way roads. Return true if a traveler can get from the departure city to the arrival city, passing through any number of cities on the way.

https://codezym.com/question/426-road-trip-between-cities

### 60. Undirected Graph Path Queries

Each index of arr is a node, and two nodes are connected when their values differ by at most diff. For each query "u,v", return whether there is a path between node u and node v.

https://codezym.com/question/147-undirected-graph-path-queries

### 61. Find Number at Position

Arrange cards labeled 1 to digitCount in every possible order and sort the numbers they form from smallest to largest. Return the number at the given position.

https://codezym.com/question/427-find-number-at-position

### 62. Find Repeated Candy Batches

Candies are listed by flavor in packing order. Return the start and end index of every unbroken batch of at least three candies with the same flavor.

https://codezym.com/question/428-find-repeated-candy-batches

### 63. Locate Parcel Weight Group

Parcels stand in a row from lightest to heaviest. Find the first and last positions of a given weight in O(log n) time, or return -1 for both if no parcel has that weight.

https://codezym.com/question/429-locate-parcel-weight-group

### 64. Array Range Update Queries

Each query updates all elements from index l to index r to value k. Return the final state of the array after processing all queries in order.

https://codezym.com/question/148-array-range-update-queries

### 65. Router Reachability on Broadcast and Shutdown Message

Working routers broadcast a shutdown message to other working routers within range, then shut down. Determine whether the message initiated at the source eventually reaches the destination.

https://codezym.com/question/149-router-reachability-broadcast-shutdown-message

### 66. First Bad Product Version

All versions after the first bad one are also bad. Find the first bad version among n versions using the isBadVersion API, with as few calls as possible.

https://codezym.com/question/150-first-bad-product-version

### 67. Longest Path in Grid

Enter the grid from any empty cell in the first row and exit from any empty cell in the last row, moving left, right, up or down through empty cells only. Return the length of the longest path that never visits a cell twice.

https://codezym.com/question/152-longest-path-grid

### 68. Merge Working Hour Intervals Timeline

Split working schedules into the smallest non-overlapping intervals whose active-person set stays constant. Merge consecutive intervals containing the same people.

https://codezym.com/question/153-merge-working-hour-intervals-timeline

### 69. Days When Everyone is Free

Each record "id,start,end" blocks one person from day start to day end. Return all days from 1 to d on which everyone is free. The follow-up asks for the days when at least k people are free.

https://codezym.com/question/154-days-when-everyone-is-free

### 70. Size of Unpainted Segments

Paint intervals on a number line one by one. For each interval, return the size of the part that wasn't already painted by an earlier interval.

https://codezym.com/question/155-size-of-unpainted-segments

### 71. Overall Distance Error Between Checkpoints and Samples

Compare noisy position samples with a few exact checkpoints. For each sample, work out the expected position between its two surrounding checkpoints, and return the sum of all the distance errors.

https://codezym.com/question/156-distance-error-checkpoints-samples

### 72. Minimum CPUs Needed for Earliest Tasks Completion

Each task has the same length taskLength. A task may start at its given start time or at any later time. Find the minimum number of CPUs needed so that all tasks finish as early as possible.

https://codezym.com/question/157-cpus-needed-earliest-tasks-completion

### 73. Total Scores of Leaf Domains

A leaf domain has no child domains in the input. Return every leaf domain with its total score, which is its own score plus the scores of all its ancestor domains in the input.

https://codezym.com/question/158-total-scores-leaf-domains

### 74. Place Nth Rook

An N x N board already has N - 1 rooks that don't attack each other, but you aren't told where they are. Use the rook counts given for some rectangles to find where the Nth rook should go.

https://codezym.com/question/159-place-nth-rook

### 75. Find Most Active Users in Chat Logs

Register chat events and measure each user by the number of distinct people they have contacted. Return the most active user or the top k users at the current time.

https://codezym.com/question/160-most-active-users-chat-logs
