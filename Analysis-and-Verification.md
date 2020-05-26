





# Node and Taskflow Typing 

A taskflow is well-typed if all its nodes are well-typed.

<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{&space;\forall&space;N&space;\in&space;Spec&space;:&space;\Gamma&space;\vdash&space;N&space;}{&space;\Gamma&space;\vdash&space;Spec&space;}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{&space;\forall&space;N&space;\in&space;Spec&space;:&space;\Gamma&space;\vdash&space;N&space;}{&space;\Gamma&space;\vdash&space;Spec&space;}" title="\frac{ \forall N \in Spec : \Gamma \vdash N }{ \Gamma \vdash Spec }" /></a>

A node is well-typed if all its (input) templates are well-typed.

<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{&space;\forall&space;\tau&space;\in&space;N&space;:&space;\Gamma&space;\vdash&space;\tau&space;:&space;T&space;}{&space;\Gamma&space;\vdash&space;N&space;}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{&space;\forall&space;\tau&space;\in&space;N&space;:&space;\Gamma&space;\vdash&space;\tau&space;:&space;T&space;}{&space;\Gamma&space;\vdash&space;N&space;}" title="\frac{ \forall \tau \in N : \Gamma \vdash \tau : T }{ \Gamma \vdash N }" /></a>

---

# Template Typing 

There are multiple types of templates defined in the template grammar. 

## Constant Template Typing

Constant templates are typed according to their constant values.

<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{&space;\tau_c&space;=&space;c&space;\quad&space;\Gamma&space;\vdash&space;c&space;:&space;T&space;}{&space;\Gamma&space;\vdash&space;\tau_c&space;:&space;T&space;}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{&space;\tau_c&space;=&space;c&space;\quad&space;\Gamma&space;\vdash&space;c&space;:&space;T&space;}{&space;\Gamma&space;\vdash&space;\tau_c&space;:&space;T&space;}" title="\frac{ \tau_c = c \quad \Gamma \vdash c : T }{ \Gamma \vdash \tau_c : T }" /></a>



## Key Lookup Template Typing

For key lookups to be well-typed, the inner template has to evaluate to a value.
Often, constant templates are used, so the static check is possible.

Every incoming edge has to have at least one node with an output at the desired location with desired type `T`, and no other node which overrides that location with a different type `T'`.

The arrow type (dependent, dispatched, crossed) does not matter.
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{&space;\begin{matrix}&space;\Gamma&space;\vdash&space;\tau&space;=&space;v&space;:&space;String&space;\\&space;\forall&space;e&space;\in&space;E_{in}(N)&space;:&space;\left\{\begin{matrix}&space;\exists&space;M&space;\in&space;pre(N,e)&space;:&space;\Gamma&space;\vdash&space;L_M&space;=&space;v&space;:&space;T&space;\\&space;\not&space;\exists&space;M&space;\in&space;pre(N,e)&space;:&space;\Gamma&space;\vdash&space;L_M&space;=&space;v&space;:&space;T'&space;\text{&space;with&space;}&space;T&space;\not&space;=&space;T'&space;\end{matrix}\right.&space;\end{matrix}&space;}{&space;\Gamma&space;\vdash&space;\{\tau&space;\}&space;:&space;T}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{&space;\begin{matrix}&space;\Gamma&space;\vdash&space;\tau&space;=&space;v&space;:&space;String&space;\\&space;\forall&space;e&space;\in&space;E_{in}(N)&space;:&space;\left\{\begin{matrix}&space;\exists&space;M&space;\in&space;pre(N,e)&space;:&space;\Gamma&space;\vdash&space;L_M&space;=&space;v&space;:&space;T&space;\\&space;\not&space;\exists&space;M&space;\in&space;pre(N,e)&space;:&space;\Gamma&space;\vdash&space;L_M&space;=&space;v&space;:&space;T'&space;\text{&space;with&space;}&space;T&space;\not&space;=&space;T'&space;\end{matrix}\right.&space;\end{matrix}&space;}{&space;\Gamma&space;\vdash&space;\{\tau&space;\}&space;:&space;T}" title="\frac{ \begin{matrix} \Gamma \vdash \tau = v : String \\ \forall e \in E_{in}(N) : \left\{\begin{matrix} \exists M \in pre(N,e) : \Gamma \vdash L_M = v : T \\ \not \exists M \in pre(N,e) : \Gamma \vdash L_M = v : T' \text{ with } T \not = T' \end{matrix}\right. \end{matrix} }{ \Gamma \vdash \{\tau \} : T}" /></a>

Examples that can be type-checked:

* `"{x}" : T`, where `x` is assigned by a previous node with `L<T> = "x"`.
* `"{{x}}" : T`, where `"{x}"` has to be well-typed `String`. In addition, the value `v` of `"{x}"` has to be known and there is a previous node with `L<T> = "v"`. Additional layers of indirection need more static information.

The type rule is similar to a variable assignment where `goto`s are allowed, with the difference that it depends on all possible incoming `goto` uses.


## Location and Template Binding

Locations can depend on the template type, e.g. `EchoNode`.

<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{&space;\Gamma&space;\vdash&space;\tau&space;:&space;T&space;}{&space;\Gamma&space;\vdash&space;L_\tau&space;=&space;v&space;:&space;T&space;}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{&space;\Gamma&space;\vdash&space;\tau&space;:&space;T&space;}{&space;\Gamma&space;\vdash&space;L_\tau&space;=&space;v&space;:&space;T&space;}" title="\frac{ \Gamma \vdash \tau : T }{ \Gamma \vdash L_\tau = v : T }" /></a>