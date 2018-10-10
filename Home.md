# Triangle Wiki
Here is a description about implementing this program.
# Assumptions
There are different implementation for determining the type of a triangle by passing the sides lengths.
The simplest way is a static method that just check the rules for determining the type of triangle and return that, it is fast and efficient, but not scalable. For implementing a good and scalable code we should consider some assumption, which changing them will change the base of implementation.
## 1. The sides’ length of triangle is dynamic or static.
If the sides can change after creating a triangle, the triangle have state instead of type and it should be change after it created.
## 2. A multi-type triangle is possible or not.
A multi-type triangle means that an equilateral triangle is an isosceles and scalene, and an isosceles triangle is a scalene.

# My Assumptions
In this implementation, I assumed that the sides is static and a triangle have a single type that is the most specific type.
