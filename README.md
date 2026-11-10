# TypeScript Assignment

This repository contains TypeScript problem solving of 8 coding problems and 2 short blog posts.

## Overview

The coding problems are in [`solutions.ts`](./solutions.ts) and cover these TypeScript concepts:

1. **Optional parameters:** `multiplyValue` handles an optional multiplier, including `0`.
2. **Type narrowing:** `processInput` uses `typeof` to handle `string | number | boolean`.
3. **Readonly labeled tuples:** `formatCoordinate` formats a `[latitude, longitude, locationName]` tuple.
4. **Generics with rest parameters:** `concatenateArrays` merges any number of arrays of the same type.
5. **Interfaces and array filtering:** `getPopularCourses` filters published courses by student count.
6. **Generic constraints with `keyof`:** `pluckValues` extracts a property from every item in an array.
7. **Classes and access modifiers:** `Employee` and `Manager` use `protected`, `private`, and inheritance.
8. **Typed Promises:** `validateAgeAsync` resolves or rejects based on age.

## Blog Posts

- [Type Narrowing in TypeScript](./type-narrowing.md)
- [Type vs Interface in TypeScript](./type-vs-interface.md)

## Project Structure

```
├── README.md
├── solutions.ts
├── type-narrowing.md
└── type-vs-interface.md
```
