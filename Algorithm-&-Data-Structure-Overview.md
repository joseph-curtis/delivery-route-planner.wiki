> <ins>**WGUPS Algorithm Overview**</ins><br>
> Joseph Curtis<br>
> 5/07/2023<br>
> C950 Data Structures and Algorithms II

# Introduction

This documentation presents an algorithm and data structure used in a Python application that efficiently loads packages onto trucks and determines the optimal delivery route. The algorithm implemented is the nearest-neighbor algorithm, which is a heuristic algorithm commonly used for solving the traveling salesman problem. The data structure used is a chaining hash table, which provides fast and constant-time access to package information. This document details the performance analysis of the algorithm and data structure in the application, demonstrating their effectiveness in solving the delivery routing problem. The results show that the algorithm and data structure are practical solutions for real-world delivery management scenarios.

***

# A. Algorithm Identification

The self-adjusting algorithm used in this Python program is the nearest neighbor algorithm, which is a type of greedy algorithm. The program utilizes the nearest neighbor algorithm to determine the next stop for the truck based on the minimum distance to the next package destination address. This is evident from the `model.min_distance_address_from` function call used in the `controller.truck_deliver_packages` function.

The function is self-adjusting because it is dependent on the state of the truck's inventory of packages, which changes with each iteration of the `controller.truck_deliver_packages` function. As the truck travels and delivers packages, the list of packages in its inventory ( `truck_packages` ) decreases, and the algorithm recalculates the closest package destination address based on the updated list. This self-adjustment ensures that the algorithm always selects the closest package destination address from the remaining packages in the inventory, even if the truck has already delivered some packages and the remaining packages are located closer to the current address. Therefore, the `model.min_distance_address_from` function adapts to the changing state of the truck's inventory and adjusts its decision based on the current state, making it self-adjusting.

***

# B. Program Overview

## B1. Logic Comments

The `truck_deliver_packages` function is responsible for delivering packages by calculating the optimal route for the delivery truck to visit each package destination and deliver the packages. The function employs a self-adjusting nearest neighbor algorithm to determine the order in which to deliver the packages. Here's an outline of the algorithm's logic using pseudo-code:

    DEFINE function truck_deliver_packages(truck, city_map):
    SET current_address to starting_address
    FOR-EACH package in the truck_packages list:
        # Get the address in the truck_packages list closest to current_address
        1. SET closest_distance variable to infinity
        2. SET nearest_package_address variable to the current_address
        3. FOR-EACH package in the truck_packages list:
              a. CHECK the distance between current_address and the package's 
                 destination in the city_map's edge_weights dictionary
              b. IF the distance is found,
                 AND the distance is LESS THAN the closest_distance:
                     i. UPDATE the closest_distance to this value
                    ii. UPDATE the nearest_package_address to the 
                        package's destination
              c. IF the distance IS NOT found, print an error message       
                 indicating that there is no edge between the current_address
                 and package's destination in the city_map graph
        END-FOR-LOOP

        # Travel to the nearest package destination
        4. TRY the following:
              a. CHECK the distance between current_address and 
                 nearest_package_address in the city_map's edge_weights dictionary
              b. IF the distance is found, SET the distance_to_package variable 
                 to this value
        5. IF the distance IS NOT found:
               Print an error message indicating that there is no edge between 
               current_address and nearest_package_address in the city_map graph

        # Update the truck’s miles traveled and get time delta
        6. ADD distance_to_package to the truck’s miles_traveled
        7. SET travel_time_hours to: distance_to_package / truck.speed_mi_hr
        8. CALL from datetime function timedelta(hours=travel_time_hours),
           and SET travel_delta to the returned value

        # Deliver the package(s)
        9. FOR-EACH package in the truck_packages list:
              a. IF the package’s destination EQUALS nearest_package_address:
                     i. SET delivery_time to: truck.departure_time + travel_delta
                    ii. SET the package’s time_delivered to: delivery_time
                   iii. SET the package’s status to the concatenated string: 
                        ("Delivered: " + delivery_time)
                    iv. REMOVE the package from the truck_packages list
              END-IF

              # Update the current address to the next package destination
              b. SET current_address to: nearest_package_address
        END-FOR-LOOP

    END-FOR-LOOP
    # Return the delivery truck after delivering all the packages
    RETURN truck


The pseudo-code describes the following steps:

1. Set the current address to the starting address of the delivery truck.
2. For each package in the truck's inventory:
    1. Find the nearest package destination to the truck’s current position.
    2. Travel to the nearest package destination by calculating the distance and travel time and updating the truck's attributes.
    3. Deliver the package by updating the package's delivery time and status and removing it from the truck's inventory.
    4. Update the truck's current address to the package destination.
3. Repeat steps i &ndash; iv until all packages have been delivered.
4. Return the delivery truck with its updated route and package delivery status.

**_Note:_** The above pseudo-code assumes that the `Vertex` and `Graph` classes have already been defined elsewhere in the code. The Vertex class represents a point on a map and has a label attribute, while the Graph class represents a map of the city and has an `edge_weights` dictionary that maps pairs of Vertex objects to distances between them. The `truck_packages` list contains package objects with a destination attribute that is a Vertex object. The `timedelta` function is a built-in Python function within the `datetime` class.


## B2. Development Environment

The development environment I used for this Python project includes IntelliJ PyCharm 2022.3.3 (Community Edition) using Python 3.11.2 and Windows 10 operating system running on an x86-64 AMD Ryzen 7 processor. No external libraries were used, as stated in the requirements.

## B3. Space-Time and Big-O

To analyze the time and space complexity of the program, we examine each function:

1. `min_distance_address_from` function:
 This function loops through all the packages in the truck to find the nearest package destination to the current address. The loop has a time complexity of $O(n)$, where $n$ is the number of packages in the truck. The function uses constant space, so the space complexity is $O(1)$.

1. `truck_deliver_packages` function:
 This function has a loop that iterates through all the packages in the truck. The loop has a time complexity of $O(n)$, where $n$ is the number of packages in the truck. Within the loop, there are two nested loops: one to find the nearest package destination ( `min_distance_address_from` ) and another to unload the package. The time complexity of each nested loop is $O(n)$, so the total time complexity within the loop is $O(n^2)$. Additionally, there is another loop that updates the delivery route by returning to the starting address. This loop has a time complexity of $O(1)$. Therefore, the total time complexity of the function is $O(n^2 + 1)$, which simplifies to $O(n^2)$.

 The function uses constant space except for the `truck.route_list` list, which grows with each iteration of the loop. Therefore, the space complexity of the function is $O(n)$, where $n$ is the number of packages in the truck.

1. `min_distance_address_from` and `distance_between` functions:
 Both these functions use constant space, and their time complexity is $O(1)$.

Therefore, the overall time complexity of the program is $O(n^2)$, and the space complexity is $O(n)$, where $n$ is the number of packages in the truck.

## B4. Scalability and Adaptability

The previous solution is capable of scaling and adapting to a growing number of packages because it uses a simple and efficient algorithm that does not depend on the number of cities or packages. However, the solution does have some shortcomings when it comes to scaling. As the number of packages grows, the algorithm will take longer to find the nearest package destination, but the time complexity of the algorithm is $O(n^2)$, which means it is not overly sensitive to a growing number of packages, given the maximum number of packages each truck can carry (sixteen).

The packages are all stored in a chaining hash map data structure, which is an efficient and adaptable data structure for storing a large number of packages and will scale up and adapt to a growing number of packages.

The main advantage of using a chaining hash map to store packages is that it provides constant time average case access to each package, making it efficient to retrieve packages from the map, even as the number of packages grows. This is because the time complexity of accessing an element in a chaining hash map is $O(1)$ on average, meaning it does not depend on the size of the map.

Another advantage of a chaining hash map is that it can adapt to a growing number of packages by resizing the map when necessary. As the number of packages delivered per day increases, the load factor of the map also increases, which can lead to decreased performance. To mitigate this, a chaining hash map can be resized during initialization by increasing the number of buckets, which will distribute the packages more evenly and improve performance.

## B5. Software Efficiency and Maintainability

The software is efficient, in that the Big-O time complexity of the entire program is $O(n^2)$ which is polynomial time. This ensures the program will not slow down significantly with ever larger and larger packages delivered per day.

The software is easy to maintain because it is divided into smaller modules that focus on each step of the program in operation (data modeling, program initialization, user interface). Each class is separate and has a distinct function. The project overall has comments explaining critical steps carried out, and each class and method had NumPy docstrings for documentation. This easily allows future developers to review and summarize key components while reviewing the code. Processes that appear more than once are compartmentalized into a function, which can be called as often as needed. This hides implementation details which can be useful when getting an overall general picture of a complex function.

## B6. Self-Adjusting Data Structures

Hash tables have several strengths and weaknesses:

#### Strengths:

1. Fast retrieval: Hash tables provide very fast retrieval of data, with an average time complexity of $O(1)$ or constant time, for most operations. This makes them ideal for applications that require fast data access.
2. Key-value structure: Hash tables can store key-value pairs of any data type, making them versatile and adaptable to a wide range of applications.
3. Memory efficiency: Hash tables can store a large amount of data in a small amount of memory, making them a good choice for applications with limited memory resources.

#### Weaknesses:

1. Hash collisions: Hash tables can experience collisions when two different keys map to the same hash value. This can slow down access times, as additional work is required to resolve the collision.
2. Limited sorting: Hash tables do not support sorting by the keys. This can be problematic when sorting is required for certain operations.
3. Space complexity: Hash tables require additional space to store the hash values and buckets. This can make them less memory efficient than other data structures, particularly for smaller data sets.

***

# C. Original Code

Project source files are found under the src/ directory; main.py has identifying comments, and each module has documentation within.

\* See: [project source files](https://github.com/joseph-curtis/delivery-route-planner/tree/master/src)

## C1. Identification Information

This is the header of the _`main.py`_ file, with identification clearly shown.

 <a href="https://i.ibb.co/cwN7Pc8/C1-screenshot.png">
 <img src="https://i.ibb.co/cwN7Pc8/C1-screenshot.png" width="528" height="375" alt="main.py file header identification" title="main.py file header identification">
 </a>

## C2. Process and Flow Comments

Class and method docstrings are shown in white text. In-line comments that document step-by-step are shown in blue.

 <a href="https://i.ibb.co/2tqHydH/C2a-screenshot.png">
 <img src="https://i.ibb.co/2tqHydH/C2a-screenshot.png" width="658" height="690" alt="class docstring (code screenshot)" title="Class docstring">
 </a>

 <a href="https://i.ibb.co/M8x6Yb1/C2b-screenshot.png">
 <img src="https://i.ibb.co/M8x6Yb1/C2b-screenshot.png" width="597" height="576" alt="method docstring (code screenshot)" title="method docstring">
 </a>

 <a href="https://i.ibb.co/X2bcrqX/C2c-screenshot.png">
 <img src="https://i.ibb.co/X2bcrqX/C2c-screenshot.png" width="547" height="469" alt="in-line comments shown in main (code screenshot)" title="in-line comments shown in main">
 </a>

 <a href="https://i.ibb.co/KzDb3fb/C2d-screenshot.png">
 <img src="https://i.ibb.co/KzDb3fb/C2d-screenshot.png" width="617" height="672" alt="in-line comments showing step-by-step details" title="in-line comments showing step-by-step details">
 </a>

***

# D. Data Structure

The provided code has an implementation of a Chaining Hash table, which is a suitable data structure for storing package information and performing well in a nearest-neighbor algorithm. Hash tables can provide fast access to values based on their keys, making them useful for implementing lookup tables, which is how the hash map is used in this program.

## D1. Explanation of Data Structure

In the `ChainingHashTable` data structure, package IDs are used as keys to store and retrieve package information. The hash table stores data by hashing the key (in this case, the package ID) to an index in the hash table using the built-in `hash()` function. This index is then used to determine the bucket (a list) where the data is stored.

When retrieving data, the `get()` method hashes the key to find the index, then searches the corresponding bucket for the key. The search is done by iterating through the bucket, comparing each key in the bucket to the provided key until a match is found. If a match is found, the associated value is returned.

The hash table retrieves information more accurately and efficiently than a simple linear search because the hash function distributes keys uniformly across the buckets of the hash table, which allows for constant-time access to data in most cases. When a key is provided to retrieve data, the hash function returns the index where the data is stored, which enables the `get()` method to directly access the bucket containing the data, rather than having to iterate through all the buckets. Therefore, the hash table provides faster access to data with a runtime complexity of $O(1)$ for most operations, making it an efficient and effective data structure for storing and retrieving package information.

***

# E. Hash Table

The hash table has a function, `insert(key, value)` which is how data is stored inside. The required components (package ID, address, deadline, city, zip, weight, and status) are bundled together in a package object, which is given as the value in the key-value pair. The package ID number is used as the key, which goes through a hash function to find the bucket in which to store the key-value pair as a tuple object.

***

# F. Look-Up Function

The method `get(key)` within the hash table class performs a look-up using the package's ID as the key and returning the package object as the value associated with that key. Again, the package object is the container that holds all the details about a specific package (as mentioned in [Section E: Hash Table](#e-hash-table)).

***

# G. Interface

The program has four functions accessible from the main menu. Option `1` shows all packages and statuses at the end of the day. Option `2` has the user input a time and package ID and shows that package's status at the given time. Option `3` shows the status of all packages at the user-given time. Option `4` exits the program.

## G1. First Status Check

 <a href="https://i.ibb.co/0VZjt3d/G1-screenshot.png">
 <img src="https://i.ibb.co/0VZjt3d/G1-screenshot.png" width="614" height="606" alt="first status check" title="first status check">
 </a>

## G2. Second Status Check

 <a href="https://i.ibb.co/W2HcjkR/G2-screenshot.png">
 <img src="https://i.ibb.co/W2HcjkR/G2-screenshot.png" width="616" height="604" alt="second status check" title="second status check">
 </a>

## G3. Third Status Check

 <a href="https://i.ibb.co/gmd1wYV/G3-screenshot.png">
 <img src="https://i.ibb.co/gmd1wYV/G3-screenshot.png" width="616" height="607" alt="third status check" title="third status check">
 </a>

***

# H. Screenshots of Code Execution

 <a href="https://i.ibb.co/Gcr0WMB/H1-screenshot.png">
 <img src="https://i.ibb.co/Gcr0WMB/H1-screenshot.png" width="664" height="690" alt="menu option 1 code execution screenshot" title="menu option 1 code execution">
 </a>

Examples showing option `2` :

 <a href="https://i.ibb.co/K7XHZ90/H2-screenshot.png">
 <img src="https://i.ibb.co/K7XHZ90/H2-screenshot.png" width="593" height="566" alt="menu option 2 code execution screenshot examples" title="menu option 2 code execution examples">
 </a>

***

# I. Nearest-Neighbor Algorithm Justification

## I1. Strengths of Chosen Algorithm

Two strengths of the nearest neighbor algorithm used in the package delivery project are:

**Efficiency:** The nearest neighbor algorithm is an efficient algorithm for finding a solution to the traveling salesman problem, especially when the number of destinations is large. In the package delivery project, the algorithm is used to find the nearest package delivery location from the current truck location. Since the algorithm calculates the distance between two vertices using a graph data structure, it can quickly identify the closest package delivery location and reduce the time required to deliver all the packages.

**Adaptability:** The nearest neighbor algorithm is a flexible algorithm that can adapt to different situations. In the package delivery project, the algorithm can adjust the delivery route depending on the location of the packages and the traffic conditions. This adaptability is especially useful when new packages are added as the truck picks up more cargo from the hub, or when a delivery location becomes inaccessible due to road construction or other factors. The algorithm can quickly recalculate the optimal route to ensure all packages are delivered on time.

Overall, these strengths make the nearest neighbor algorithm an excellent choice for the package delivery project, as it allows the delivery process to be completed efficiently and adapt to changing circumstances.

## I2. Verification of Algorithm

The algorithm used in the application meets all the requirements of the solution by:

- Keeping track of the total combined miles traveled by all trucks, and ensuring it is less than 140. The total miles are printed at the end of Option `1` and Option `3` reports, and it states 115.6 combined miles traveled.
- All packages were delivered before the delivery deadline.
- Packages were delivered according to their delivery requirements. This is shown in the application interface:
  - Select Option `2` to view package #9. Note that for any time before 10:20 a.m., package #9 status is "wrong address listed". The package leaves the hub at 10:20 a.m. on truck 2.
  - Select Option `3`; enter 0800 for 8:00 a.m. Note that packages #13, #14, #15. #16, #19, and #20 all go out for delivery on truck 1, the same truck (to be delivered together).
  - Select Option `3`; enter 0800 for 8:00 a.m. Note that packages #3, #18, #36, and #38 are all delivered by truck 2, as required.
  - Select Option `3`; enter a time before 9:05 a.m. Note that packages #6, #25, #28, and #32 all have the status "Delayed on flight". Selecting 9:05 a.m. shows the package's status as waiting at the hub until the packages are finally picked up by truck 1 at 9:37 a.m.

## I3. Other possible Algorithms

Two algorithms different from the nearest neighbor algorithm (provided in [Section A: Algorithm Identification](#a-algorithm-identification)) that could meet the scenario's requirements are:

#### 1. Dijkstra's algorithm.

> "Dijkstra's algorithm is a popular algorithms _[sic]_ for solving many single-source shortest path problems having non-negative edge weight in the graphs i.e., it is to find the shortest distance between two vertices on a graph. It was conceived by Dutch computer scientist Edsger W. Dijkstra in 1956."

&mdash; itsadityash, _GeeksforGeeks_, (March 10 2023)

#### 2. Bellman-Ford Algorithm.

> "The Bellman-Ford algorithm emulates the shortest paths from a single source vertex to all other vertices in a weighted digraph. It is slower than Dijkstra's algorithm for the same problem but more versatile because it can handle graphs with some edge weights that are negative numbers. Alfonso Shimbel proposed the algorithm in 1955, but it is now named after Richard Bellman and Lester Ford Jr., who brought it out in 1958 and 1956. In 1959, Edward F. Moore published a variation of the algorithm, sometimes referred to as the Bellman-Ford–Moore algorithm."

&mdash; Soni Upadhyay, _Simplilearn_, (February 13 2023)

## I3A. Algorithm Differences

#### Bellman-Ford & nearest-neighbor

Here are two attributes that can be compared between the Bellman-Ford algorithm and the nearest neighbor algorithm:

1. **Time complexity:** The Bellman-Ford algorithm has a time complexity of $O(V \cdot E)$, where $V$ is the number of vertices in the graph and $E$ is the number of edges (Lumunge, 2021). On the other hand, the nearest neighbor algorithm has a time complexity of $O(n^2)$, where $n$ is the number of packages to be delivered (Weru, 2019). In general, the Bellman-Ford algorithm is slower than the nearest neighbor algorithm, especially when the graph is dense and has many edges. However, the Bellman-Ford algorithm can handle negative edge weights, which the nearest neighbor algorithm cannot.

2. **Optimality:** The Bellman-Ford algorithm guarantees that it will find the shortest path from a source vertex to all other vertices in the graph, as long as there are no negative-weight cycles in the graph. This means that the solution provided by the Bellman-Ford algorithm is optimal. On the other hand, the nearest neighbor algorithm does not guarantee an optimal solution. Although the nearest neighbor algorithm is a heuristic algorithm that tries to find a good solution, it may not always find the shortest path. In practice, the solution provided by the nearest neighbor algorithm may be close to optimal, but there is no guarantee.

#### Dijkstra's & nearest-neighbor

Dijkstra's algorithm and the nearest neighbor algorithm are both used for finding the shortest path in a graph. However, there are several differences between the two algorithms, including:

1. **Time complexity:** Dijkstra's algorithm has a time complexity of $O(E \cdot \log{V} )$, where $E$ is the set of edges and $V$ is the set of vertices in the graph (Programiz, 2019). On the other hand, the nearest neighbor algorithm has a time complexity of $O(n^2)$, where $n$ is the number of vertices (Weru, 2019). In general, Dijkstra's algorithm is more efficient for finding the shortest path in a graph with many vertices and edges, while the nearest neighbor algorithm may be more appropriate for smaller graphs.

2. **Advantage/disadvantage:** In the context of a program to deliver packages, Dijkstra's algorithm may be a better choice if the graph is large and complex, and finding the optimal path is critical. However, the nearest neighbor algorithm may be a more suitable choice if the graph is smaller, and the goal is to find a reasonably good solution quickly. This is because Dijkstra's algorithm guarantees to find the optimal solution, i.e., the shortest path between two points, whereas the nearest neighbor algorithm is a heuristic algorithm and does not guarantee finding the optimal solution. While it may be faster than Dijkstra's algorithm in some cases, the solution it finds may not be the best possible solution.

***

# J. Different Approach

One improvement to the application would be to automate the loading of the trucks. This could be accomplished by adding a `truck_load_packages` function in the `controller` module, then calling this function in `main` instead of the `load_trucks_manual` function. By having an algorithm choose which packages to load onto a truck, it can load only packages that are close together, thus making trips shorter. This will also make the application more module, as specific lists of packages can be loaded onto different trucks by calling the function multiple times.

***

# K. Chaining Hash Table Data Structure Justification

## K1. Verification of Data Structure

The data structure used in the application meets all the requirements:

- Keeping track of the total combined miles traveled by all trucks, and ensuring it is less than 140. The total miles traveled by all trucks is 115.6 combined.
- All packages were delivered before the delivery deadline.
- All packages were delivered according to their delivery specifications.
- An efficient hash table with a look-up function is present (as mentioned in [Section D: Data Structure](#d-data-structure) and [Section F: Look-Up Function](#f-look-up-function)).
- The package information and status can be verified through the user interface, and all information is accurate (as shown in [Section G: Interface](#g-interface)).

## K1A. Efficiency

Adding packages to the hash table does not affect the time complexity of the look-up function until the number of packages in the hash table exceeds the number of buckets used (the default is set to 31). This assumes packages have sequential IDs and start at ID #1. When the number of packages exceeds the number of buckets, at least one bucket must hold more than one package object, which means the look-up function must search the bucket's list of packages. This is because the type of data structure used is a chaining hash table that does not automatically resize itself. If a hash table can be resized so that there are at least as many buckets as there are objects stored, the time complexity of the lookup function will be $O(1)$. Otherwise, the time complexity of a chaining hash table is $O(n)$, where $n$ is the number of objects (packages) stored in the bucket to be searched.

## K1B. Overhead

Adding packages to the hash table adds to the data structure space usage in a linear fashion. This is because the overhead of the chaining hash table is set up when the table is first initialized and does not change when adding or removing package objects. The space complexity of the data structure is $O(n \cdot b)$ where $n$ is the number of packages to store within the hash table, and $b$ is the number of bytes a single package object takes up.

## K1C. Implications

Adding trucks does not affect the look-up time or space usage of the hash table. This is because all packages are stored in a single hash table without any truck info. Trucks have lists that hold references to packages, but that does not affect the space usage of the hash table itself, nor does having multiple trucks referencing the same hash table affect in any way the look-up time.

Adding cities (destination vertices) also does not affect the look-up time or space usage of the hash table. This is because the hash table in this application is only used to store information associated with packages. Each package has a vertex stored as the destination, but that is independent of how many total vertices there are to choose from. Vertices are stored in the Graph data structure.

## K2. Other Data Structures

Two data structures that can be used to store packages for delivery are:

1. **Binary Search Tree:** A binary search tree is a tree data structure in which each node has at most two children, and the left child is always less than the parent, while the right child is always greater than the parent. Binary search trees have efficient search, insertion, and deletion operations, which makes them suitable for storing and retrieving package objects.
2. **Priority Queue:** A priority queue is an abstract data type that stores elements in a particular order. Each element is assigned a priority and elements with higher priority are dequeued first. Priority queues can be implemented using a variety of data structures such as heaps, binary trees, and arrays. They are useful for storing packages that need to be delivered in a specific order, such as packages with the highest priority or packages that need to be delivered first.

## K2a. Data Structure Differences

#### Binary Search Tree & Chaining Hash Table

A binary search tree and a chaining hash table are two different data structures used for storing and retrieving information efficiently. Here's a comparison between the two data structures:

1. **Structure:** A binary search tree is a hierarchical data structure where each node has at most two children (left and right), and all the nodes on the left subtree of a node have a smaller value than the node itself, and all the nodes on the right subtree of a node have a larger value than the node itself.
 On the other hand, a chaining hash table is an array of linked lists where each element of the array is a bucket that can hold multiple values. The hash function is used to determine the index of the array where the value will be stored. If two different keys hash to the same index, they are stored in the same linked list (chained) associated with that index.
2. **Usage:** A binary search tree is suitable for scenarios where the data is sorted and the search operations are frequent, and the data is not uniformly distributed. A chaining hash table is suitable for scenarios where the search operations are frequent, the data is uniformly distributed, and the size of the dataset is known.

#### Priority Queue & Chaining Hash Table

A priority queue and a chaining hash table are two additional data structures that can be used in a program to deliver packages. Here are two attributes to compare them:

1. **Mappings:** A chaining hash table maps a key to a value (package information) using a hash function. On the other hand, a priority queue is a data structure that allows the mapping of an element to a priority value. In a group of packages to be delivered, a priority queue can be used to map packages to their delivery priority. Packages with earlier deadlines get higher priority. The main advantage of a priority queue over a chaining hash table is that it can sort the packages according to their priority, which can be useful when designing a delivery algorithm that optimizes for speed or efficiency.
2. **Structure:** A chaining hash table has a fixed-size array of buckets, each containing a linked list of entries. When inserting or looking up an element, the hash table computes the hash of the key to find the appropriate bucket and then performs a linear search through the linked list to find the entry. A priority queue, on the other hand, is typically implemented using a heap data structure, which is a binary tree with the property that the parent node's value is always less than or equal to its children's values. Inserting and deleting elements from a priority queue is efficient because it only requires a few heap operations, such as bubble-up or bubble-down, to maintain the heap property. Therefore, priority queues can be more efficient than chaining hash tables when dealing with large datasets or when computing speed is a critical factor in the delivery algorithm.

***

# L. Sources - Works Cited

itsadityash. (2023, March 10). _What is Dijkstra's Algorithm? | Introduction to Dijkstra's Shortest Path Algorithm_. GeeksforGeeks. [https://www.geeksforgeeks.org/introduction-to-dijkstras-shortest-path-algorithm](https://www.geeksforgeeks.org/introduction-to-dijkstras-shortest-path-algorithm/)

Lumunge, E. (2021, November 7). _Time & Space Complexity of Bellman Ford Algorithm_ (U. Kiao, Ed.). OpenGenus IQ. [https://iq.opengenus.org/time-and-space-complexity-of-bellman-ford-algorithm](https://iq.opengenus.org/time-and-space-complexity-of-bellman-ford-algorithm)

Programiz. (2019). _Dijkstra's Algorithm_. Programiz.com; Parewa Labs Pvt. Ltd. [https://www.programiz.com/dsa/dijkstra-algorithm](https://www.programiz.com/dsa/dijkstra-algorithm)

Upadhyay, S. (2023, February 13). _Bellman-Ford Algorithm: Pseudocode, Time Complexity and Examples_. Simplilearn; Blackstone. [https://www.simplilearn.com/tutorials/data-structure-tutorial/bellman-ford-algorithm](https://www.simplilearn.com/tutorials/data-structure-tutorial/bellman-ford-algorithm)

Weru, L. (2019, December 28). _11 Animated Algorithms for the Traveling Salesman Problem_. STEM Lounge. [https://stemlounge.com/animated-algorithms-for-the-traveling-salesman-problem](https://stemlounge.com/animated-algorithms-for-the-traveling-salesman-problem)
