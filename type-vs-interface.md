# Type VS Interface in TypeScript

Types and Interfaces serve almost identical purposes in TypeScript, except there are some fundamental distinctions between them. Despite serving to define custom types in TypeScript, they have their own features for different cases.

## Key Differences

- `interface` can be extended after the original declaration. `type` does not have this feature.

```
interface Course{
      title: string;
      topicsIncluded: string[];
      fee: number;
}

interface Course{
      instructor: string;
}
```

- You can use unions in TypeScript through `type`, which is not possible in the case of `interface`.

```
type = "user" | "admin" // possible

interface "user" | "admin" // not possible
```

- `type` cannot be written inside an `interface`

## Conclusion

both `type` and `interface` are very handy in TypeScript. `interface` is mostly conncected to objects, while `type` is friendly for unions, literals, tuples, primitives.
