## Introduction

This wiki is designed as a comprehensive guide to the Quadtree Python project. The goal of this project is to create a Python library that allows users to easily define different geometric shapes and create their Quadtree structure. In the following, the implementation steps, class structure, algorithms and practical examples are explained.

## Project structure and OOP approach

For this project, Object Oriented Approach (OOP) has been chosen. Due to its high flexibility and maintainability, this approach is very suitable for modeling geometric concepts such as points, boundaries and the Quadtree tree itself.

## Classes and their properties

**Point:** 
* The x and y coordinates hold a point in two-dimensional space.
* It provides methods for calculating the distance to another point, comparing two points, etc.

**Boundary:**
* Holds the coordinates of the upper left and lower right corners of an area.
* Provides methods to check if a point is inside the boundary, calculate the centroid of the area, etc.

**Quadtree:**
* It models the basic tree structure of the Quadtree.
* It has properties such as the border of the region, a list of points in the region, and four children (if split).
* It provides methods for splitting the tree, adding a new point, searching for points in a given region, etc.

## Algorithms

**Subdivide:**
When the capacity of a node of the tree is filled, this node is divided into four children and the available points are distributed among the children.

**Insert:**
Adds a new point to the nearest node that contains that point. If the node capacity is full, it splits the node and adds the new point to the appropriate child.

**Query:**
It recursively examines all nodes that overlap the search region and returns the points in these nodes.

## Implementation steps

**classes:**
Defining Point, Boundary, and Quadtree classes with the mentioned properties and methods.

**Implementation of main Quadtree methods:**
Detailed implementation of Subdivide, Insert, and Query methods.

**Creating circles and points:**
The Midpoint Circle algorithm is used to create points on the circle's perimeter and add them to the Quadtree tree.

**Create a large square and construct a Quadtree:**
Create a large square that covers the entire circle and build a Quadtree with a border equal to the border of the square.

**display:**
Using the Matplotlib library to graphically display the Quadtree tree and the points in it.

