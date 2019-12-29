# Javascript
**Notes from JS The Good Parts**

Documentation JS from [Drive JS notes](https://docs.google.com/document/d/1rC39-eSbBrTbYpcx3UOszQZRx5m3K6rTtamm0zPTDIk/edit?usp=sharing)

## The simplest types
Object-like type (they have methods but they're immutable):
* Number (Object-like type)
* String (Object-like type)
* Boolean (Object-like type)
* null
* undefined

All other values are Objects.

# Objects {}
## Definition:
- It's a container of properties `name: value`.
- Mutable keyed collections.
- Class-free.
- Can contain other objects.
- Arrays, functions, regexp are also objects.
- They are **passed around by reference**.

```js
const anyObject = {
   name: value
}
// name can be any string, even an empty string.
// value any JS value except undefined.
```

## Prototype
- It's an "object's object".
- Feature of JS.
- It allows one object to inherit properties from another object.
- Can reduce object initialization time and memory consumption.

### How to create an object and choose obj prototype
- Used only in retrieval.
- Some methods and operators `hasOwnProperty()` to exclude prototype properties.
- `delete to` remove a property (only own ones).

### Recommendations
- Global abatement: create a single global variable to reduce the probability of bad interactions with other apps, widgets or libraries.