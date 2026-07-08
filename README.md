### The Rules

- Decorate a method with `@abstractmethod` inside a class that inherits from `ABC`.
- Every child class **must** override every abstract method, or it stays abstract too (and can't be instantiated).
- A child that only partially overrides the abstract methods is *still* abstract.

Let's see what happens when a subclass forgets to implement one of the required methods:
