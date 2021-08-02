## Heuristic Functions in Artificial Intelligence

Intelligence is the strength and power of the human race; we have used our intelligence to improve our lives. Then, we created the concept of artificial intelligence, to amplify human intelligence and to develop and flourish civilizations like never before. 

One such algorithm is the A* Search Algorithm. This blog will explain what A* algorithm is in artificial intelligence. It also explains the steps involved in A* Search Algorithm in Artificial Intelligence. We'll also discuss its implementation in Python.

## What is A-Star (A*), an algorithm in Artificial Intelligence?

* A* Algorithm Steps
* Why is A*Search Algorithm preferred?
* A* and Its Basic Concepts
* What is a Heuristic Function?
* Admissibility of the Heuristic Function
* Consistency of the Heuristic Function
* Implementation using Python


AI can solve complex problems. [Artificial Intelligence](https://www.tutorialandexample.com/artificial-intelligence-tutorial/) can solve computational problems such as path search problems. You need to search for a route from one point to another. Sometimes, you will need to map the problem to graphs. All possible outcomes are represented as nodes. These problems can be solved by the A* algorithm.


A* was originally designed to be a general graph traversal algorithm. It was created as part of Shakey's project to create a mobile robot with artificial intelligence. It is used extensively in solving pathfinding issues in video games. 

It is versatile and flexible, so it can be used in many contexts. A* uses weighted graphs to find the best route with the lowest cost of distance and time. This makes **A* algorithm in artificial intelligence** an informed search algorithm for best-first search. Let's take a closer look at A*.

**Read about** [Top 10 Artificial Intelligence Technologies in 2021](https://www.tutorialandexample.com/artificial-intelligence-technologies-in-2020/).

## What's A* Algorithm for Artificial Intelligence?

**A* Algorithm:** A* search algorithm has a brain, which is the most significant advantage that sets it apart from other traversal methods.. This makes A* smarter than other algorithms.

**Let's look at the basics of AI concepts and how A* algorithms work. **

Imagine a maze that is so large that it takes you hours to complete manually. You can't go back to the beginning if you have completed it on foot. This means that you will need to spend a lot of effort and time trying to find the right path through this maze. You want it to be less time-consuming. 

This maze will be considered a search problem. We will then try to apply the information to any other mazes that we may encounter, as long as they all follow the same rules and structure.
These six elements are the first step in turning this maze into an search problem.

A list of possible states that we may be interested in
There is a beginning and an end state

**How to determine if we have reached the endpoint**

A series of actions to be taken in the event of potential direction/path changes
Function that informs us about the outcome of an action
A collection of costs that are incurred in various states/paths for movement

We need to map intersections between the nodes (depicted by red dots) and all possible movements towards the edges (depicted by blue lines).
A is the starting point, and B the endpoint. The nodes A, B and C are used to define the endpoint and the starting point.
[Uninformed search algorithms](https://www.tutorialandexample.com/uninformed-search-strategies/) can lead to blind paths. 

An informed search algorithm would find the path that leads you closer to your destination. Consider Rubik's cube, for example. It has many possible states and it is very difficult to find the right solution. To find the solution, you will need to use a guided search algorithm. 

## why A* is so important.

A*, unlike other algorithms, will only accept a step if it is convincingly reasonable and reasonable according to its functions. It doesn't consider non-optimal steps. This is why A* is an excellent choice for AI systems that mimic the real world, such as video games and machine-learning.

**Steps of the A* Algorithm**
First, add the first node to your open list
Next, repeat the steps.
- Find the square with the lowest F-cost in the open list. This denotes the current square.
- Now, we will move to the closed square.
- Look at 8 adjacent squares to your current square.

If it isn't possible to work with it, ignore it. If it is possible, do the following:
You can check if the item is on the open lists. If not, you can add it. As this square is a parent, you will need to make the current one. Now, you will need to record the various costs of the square such as the F, G, and H costs.

G cost is used to determine the best path if it is not on the open list. The better the path, the lower the G cost. This path may be better if the parent square is the same as the current square. You will now need to calculate the F and G scores for this square.
-You'll be done:

You can find the path by checking the closed list. Then, add the target square.
If the open list is empty or you cannot find the target square, there is no way to go.
3.You can now save the path and go backwards, starting at the target square and going to each parent square until you reach the starting square. You've found your path now.  

## Why is A*Search Algorithm preferred?

It is easy to move objects. Pathfinding is difficult. It's a complicated task. This is how it works.

It is your task to move the unit shown at the bottom of this diagram to the top. It is evident that there are no indications that the object shouldn't follow the pink lines. It chooses to go that direction. It must change its direction when it reaches the top due to the U-shaped obstacle. It then changes its direction and goes around the obstacle to reach the top. Contrary to this, A* would scan the area above the object in search of a shorter path (detailed with blue lines). 

## This is how it works.

Pathfinder algorithms such as A* can help you plan instead of waiting until you find the problem They act proactively rather than reacting to a situation. They react to situations rather than acting proactively.
It is slower than other algorithms. You can use both. Combining both can yield better results. Pathfinding algorithms provide a larger picture and long paths with obstacles which change slowly, while movement algorithms provide a local picture and shorter paths with obstacles that move faster.

## Basic Concepts and A* Algorithm

The A* algorithm is based on heuristic algorithms and helps to achieve optimality. A* is an alternative to the best-first algorithm. An algorithm can find the best solution to a problem by using optimism. These algorithms offer completeness. If there is a solution to an existing problem that can be found, the algorithm will find it.
When A* is faced with a problem, it first calculates the cost of traveling to neighboring nodes. Then it chooses the node that has the lowest cost. If The cost of the node is f(n), A* will choose the one with the lowest f(1) value. The neighboring nodes are indicated by 'n'. Below is how you can calculate the value.

f(n)=g(n)+h(n)f(n)=g(n)+h(n)
g(n = indicates the value of the shortest path from the starting point to node node n
h(n), = Heuristic approximation to the value of the node

In order to optimize the A* algorithm's efficiency, the heuristic value plays a significant role. You might need to use different functions depending on the problem to find the best solution. This is the fundamental problem in AI.

## What is a Heuristic Function and how does it work?

**Heuristic Function**: A heuristic, as it is commonly called, is a function that ranks the options in search algorithms at each step. It can produce a result by itself or in combination with an algorithm to create one. A [heuristic function](https://www.tutorialandexample.com/heuristic-functions/) is basically a way for algorithms to make faster and more efficient decisions.. This ranking is based on the best information available and allows the algorithm to choose the best branch to follow. A heuristic function must be consistent and admissible.

**Acceptability of the Heuristic Function**

If it can accurately estimate the distance between nodes 'n', and the end node, a heuristic function may be admissible. It does not overestimate and, if it does, it will be marked by 'd'. This denotes the exactitude of the solution.

**Consistency in the Heuristic Function**

If the estimated heuristic functions of a given function are equal to or less than the distance between the goal and a neighbour and the cost to reach that neighbor, then the heuristic function is consistent.
A* is a powerful algorithm that can be used to increase the effectiveness of your algorithms. Artificial intelligence performance It is a very popular search algorithm in AI. It is one the most used search algorithms in AI. The possibilities of this algorithm are limitless. The quality of the heuristic function is a key factor in the algorithm's efficiency. This algorithm is used in many software programs. A*algorithm is used in every aspect of AI. Search optimization, games, robotics and more. Machine learning The A* algorithm is an essential part of any smart program.

## Implementation With Python

This section will explain how A* algorithm is used to determine the most cost-effective route in a graph. Take a look at the graph below


The distance between nodes is represented by the numbers written on the edges, while the numbers on the nodes are the heuristic value. Let's use A* Algorithm to find the most economical way to get from A to G.

Let's begin with node A. Since A is a starting point, therefore, the value for g(x), A, is zero. From the graph, the heuristic value for A is 11.

`g(x), + h(x), = f(x).`
`0+11 =11`
`We can thus write A.`
`A=11`
We can now go from point A to point B or E. So we calculate f(x for each of them

A - B = 2 + 6, = 8
A - E = 3 + 6, = 9
We proceed with this path because the cost of A - B was less. We calculate f(x for the children nodes in B.

There is no way between C and G so the heuristic cost of C is either infinity or very high.

A - B = C = (2 + 1) + 102= 102
A - B = G = (2 +9 ) +0 = 11
This path A-B-G-G has the lowest cost, but it still costs more than A-E. We explore this path further.

A - E = (3 + 6 + 1 = 10)

Compare the cost of A-E-D with all the other paths we have taken so far. If this cost is the lowest, we continue on this path. Calculate the f(x), for the children of D

A - E-D - G = (3+ 6 + 1) +010

After comparing all of the possible paths to reach the goal, we find that A – E – D – G is the most cost-effective way to get to A.


