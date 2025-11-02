---
Proposal: ME-0011
Author: [mizchi](https://github.com/mizchi)
Status: Under review
Review and discussion: Github issue
---

I propose a new JSON enum syntax.

I'll initially propose this as a syntax, but I'm not committed to it if it can be replaced by a more generalized trait, macro or short idiom.

## Motivation

Currently, there is a problem with the amount of code required when writing FFI for JSON received from external sources.

In particular, arrays of tagged unions (e.g., `Array<A | B | C | ...>` in TypeScript) cannot be automatically derived using `FromJson`, resulting in a large amount of unsafe dynamic assertion code.

For example, when trying to write the code for an OpenAI response, most of the code becomes type casting of union types.

https://mooncakes.io/docs/tonyfettes/openai

However, when actually writing FFI multiple times, it becomes clear that it's almost always possible to pattern match.

Moonbit has a built-in Json type and its pattern matching capabilities. By extending this syntax, I propose a `json enum` type that can map values ​​to JSON without dynamic processing.

## Proposal

```js
json enum <EnumName> {
  <Variant1>(<JsonMatcher>)
  <Variant2>(<JsonMatcher>)
  ..
}
```

```js
// new syntax: json enum
json enum CounterAction {
  // Variant(JsonMatcher)
  Increment({
    "type": "increment",
    ..
  })
  Add({
    "type": "add",
    "payload": Number(_) as payload,
    ..
  })
  Other(Json)
} derive(FromJson)
```

Usage

```mbt
// usage
let json: Json = [
  {
    "type": "increment"
  },
  {
    "type": "add",
    "payload": 3
  },
]
let actions: Array[CounterAction] = @json.from_json(json)

let mut value: Int = 0
for action in actions {
  match action {
    Increment(_) => value += 1
    Add({ amount }) => value += amount.to_int()
    Other(json) => ignore()
  }
}
```

Furthermore, the `.d.ts` type definition for this json enum in the JS backend can also be uniquely defined. 

```js
// generated .d.ts
export type CounterAction =
  | {
    "type": "increment"
  }
  | {
    "type": "add",
    "payload": number
  }
  | unknown
```

(The current JS backend's enum output is almost meaningless because the property names disappear, like `{_0: "add", _1: 3}`)

# Desugar

The above code can be desugared as follows:

```js
// equivalent to
struct Increment {}
impl FromJson for Increment with from_json(self) {
  ...
}
struct Add {
  payload: Double
}
impl FromJson for Increment with from_json(self) {
  ...
}
enum CounterAction {
  Increment(Increment)
  Add(Add)
  Other(Json)
}
impl FromJson for CounterAction with from_json(self) {
  match self {
    { "type": "increment", .. } => Increment({ })
    { "type": "add", "payload": Number(_) as payload, .. } => Add({ payload })
    v => Other(v)
  }
}
```

# Why JSON matcher?

- It uses the semantics of existing JSON pattern matching, reducing the learning curve.
- It's an extension to the built-in JSON, so it's backend-independent.
- It can be implemented as a desugaring, potentially reducing implementation costs.
- A particularly useful aspect is that it avoids conflicts with Moonbit's reserved words.
  - `type` is prone to conflicts.

## Concerns

Because `as` is a postfix syntax, it may be difficult to visually determine which property is ultimately bound. However, this is a similar problem to `guard value is Some(v) else {...}` etc.

This syntax is intended for parsing JSON of tagged unions, but this alone may be too limited in its applications.

If there is a JSON enum, it seems natural that a JSON struct should also exist. 

```mbt
json struct Add {
  "type": "increment" as tag,
  "payload": Number(_) as payload
}
```

## Opinions on Union Types

When considering whether to implement this, we also need to consider whether we will implement Union types in the future.

https://github.com/moonbitlang/moonbit-evolution/pull/13

In my experience with TypeScript, primitive Union types have high inference costs, and especially when combined with subtypes (regardless of whether we implement them), the readability of errors becomes very low.

Rust's enums are clear, but they require a language-specific ABI for low-level representation. Therefore, wasm_bindgen and other FFI libraries restrict the output to const enums.
