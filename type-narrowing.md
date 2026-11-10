# Type Narrowing in TypeScript

Type narrowing in TypeScript refers to narrowing down a type from a broader to a more specific type. This helps developers avoid bugs in an efficient way.

## Ways to Narrow Down a Type

- `typeof` lets you know the specific type of the data you are working with. When you expect certain outputs based on the type of data you have, this is a handy way to sort things up.

```
// returns certain outputs based on types
const processInput = (value: string | number | boolean) => {
  if (typeof value === "string") {
    return value.trim().toLowerCase();
  } else if (typeof value === "number") {
    return value * 10;
  } else if (typeof value === "boolean") {
    return value ? "Active" : "Inactive";
  }
};
```

- You can narrow down types through the thruthiness of the data you have.

```
function greet(name: string | null | undefined) {
  if (name) {
    // name is narrowed to `string` here
    console.log(name.toUpperCase());
  } else {
    // name is `string | null | undefined` here (empty string included)
    console.log("Hello, stranger");
  }
}
```

- `in` narrowing is another way to work with. It checks whether a property exists on an object.

```
function describe(animal: { legs: number } | { wings: number }) {
  if ("legs" in animal) {
    console.log(animal.legs); // narrowed to { legs: number }
  } else {
    console.log(animal.wings); // narrowed to { wings: number }
  }
}
```

## Conclusion

Narrowing is important for type-safety. It helps to catch potential runtimes and makes the developer experience smoother in TypeScript.
