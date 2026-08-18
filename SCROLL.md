# Scroll

## Project Documentation

Each folder (or the root) should contain a .md file that describes every file and code snippet within it. This acts as a guide for other developers to quickly understand the project structure and purpose.

## File Headers

Every file should start with a header that summarizes: what it contains, what it's for, and what it connects to. This makes it easier to understand the role of each file without reading through the entire code.

## Decoupling Through Layering

When building a system, split it into as many independent layers as possible. Each layer should have no direct dependency on the others. This way, any layer can be removed or disconnected without breaking the rest — useful for debugging, scaling, or replacing parts independently.
