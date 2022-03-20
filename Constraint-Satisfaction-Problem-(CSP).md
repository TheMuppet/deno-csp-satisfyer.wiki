Welcome to the deno-csp-satisfyer wiki!


# Constraint-Satisfaction-Problem (CSP)
CPS are a part of artificial intelligence and operations research. They are a representation of mathematical questions, so that a set of objects must satisfy a set of constraints or limitations. Famous problems that can be modelled as a CSP are:
* [Eight Queens Puzzle](https://en.wikipedia.org/wiki/Eight_queens_puzzle)
* [Map Coloring Problem](https://en.wikipedia.org/wiki/Graph_coloring)
* [Maximum Cut Problem](https://en.wikipedia.org/wiki/Maximum_cut)

In the Satisfyer module we defined the CSP type as close as possible to how it is formally defined. Formally a CSP is defined as a triple:

![f1]
1. _Variables_ is a set of variables
1. _Values_ is a set of values that can be assigned to variables in _Variables_
1. _Constraints_ is a set of equations from first order logic and each element is a constraint

```ts
type CSP = {
  variables: Set<Variable>;
  values: Set<Value>;
  constraints: Set<Constraint>;
};

type Variable = string;
type Value = number | string; 
type Constraint = string;
```

 
[f1]: https://chart.apis.google.com/chart?cht=tx&chl=CSP:=<Variables,Values,Contstraints>


