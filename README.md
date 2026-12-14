# @plylang/prelude

Standard prelude for Ply. Re-exports core algebraic, numeric, logical, and container typeclasses along with their built-in instances.

- [Alt](#plylangpreludealt)
- [Alternative](#plylangpreludealternative)
- [Applicative](#plylangpreludeapplicative)
- [Apply](#plylangpreludeapply)
- [Bifunctor](#plylangpreludebifunctor)
- [Chain](#plylangpreludechain)
- [Composition](#plylangpreludecomposition)
- [Filterable](#plylangpreludefilterable)
- [Foldable](#plylangpreludefoldable)
- [Fractional](#plylangpreludefractional)
- [Functor](#plylangpreludefunctor)
- [Group](#plylangpreludegroup)
- [Logical](#plylangpreludelogical)
- [Monad](#plylangpreludemonad)
- [Monoid](#plylangpreludemonoid)
- [Number](#plylangpreludenumber)
- [Ord](#plylangpreludeord)
- [Plus](#plylangpreludeplus)
- [Remainder](#plylangpreluderemainder)
- [Semigroup](#plylangpreludesemigroup)
- [Setoid](#plylangpreludesetoid)
- [Show](#plylangpreludeshow)
- [Traversable](#plylangpreludetraversable)
- [Types](#plylangpreludetypes)

### Re-exports

- [Alt](#plylangpreludealt): `Alt`, `alt`
- [Alternative](#plylangpreludealternative): `Alternative`, `guard`
- [Applicative](#plylangpreludeapplicative): `Applicative`, `of`, `append`, `prepend`
- [Apply](#plylangpreludeapply): `Apply`, `ap`, `lift2`, `lift3`, `apFirst`, `apSecond`
- [Bifunctor](#plylangpreludebifunctor): `Bifunctor`, `bimap`, `mapLeft`, `mapRight`
- [Chain](#plylangpreludechain): `Chain`, `chain`, `join`
- [Composition](#plylangpreludecomposition): `compose`, `id`, `curry2`, `curry3`
- [Filterable](#plylangpreludefilterable): `Filterable`, `filter`, `partition`, `reject`
- [Foldable](#plylangpreludefoldable): `Foldable`, `fold`, `foldr`, `foldM`, `traverse_`, `size`, `isEmpty`, `sum`, `product`, `all`, `any`, `none`, `elem`, `intercalate`, `foldMap`, `reverse`, `sortOn`, `sort`
- [Fractional](#plylangpreludefractional): `Fractional`, `fdiv`, `floor`, `ceil`, `round`, `trunc`, `recip`
- [Functor](#plylangpreludefunctor): `Functor`, `map`, `flap`, `void`
- [Group](#plylangpreludegroup): `Group`, `invert`
- [Logical](#plylangpreludelogical): `Logical`, `and`, `or`, `not`, `truth`, `falsity`, `implies`
- [Monad](#plylangpreludemonad): `Monad`
- [Monoid](#plylangpreludemonoid): `Monoid`, `empty`, `whenMonoid`
- [Number](#plylangpreludenumber): `Number`, `add`, `sub`, `mul`, `zero`, `one`, `inc`, `dec`, `negate`, `sign`, `abs`
- [Ord](#plylangpreludeord): `Ord`, `lte`, `lt`, `gt`, `gte`, `min`, `max`, `clamp`, `between`, `compare`
- [Plus](#plylangpreludeplus): `Plus`, `emptyAlt`, `oneOf`
- [Remainder](#plylangpreluderemainder): `Remainder`, `quotRem`, `divMod`, `quot`, `rem`, `div`, `mod`
- [Semigroup](#plylangpreludesemigroup): `Semigroup`, `concat`
- [Setoid](#plylangpreludesetoid): `Setoid`, `equal`, `notEqual`
- [Show](#plylangpreludeshow): `Show`, `show`
- [Traversable](#plylangpreludetraversable): `Traversable`, `traverse`, `sequence`
- [Types](#plylangpreludetypes): `Ordering`, `LT`, `EQ`, `GT`

---

## @plylang/prelude/Alt

Associative choice over type constructors (Alt) and its Array instance.

### Classes

#### `.class Functor f => Alt f ;`

Keep the lower value when it is a result, otherwise the upper one.
An array keeps both, lower first.

- `.alt ( Alt f => ( f a ) ( f a ) -- ( f a ) )` — The lower value when it is a result, otherwise the upper one.

```ply
< 1 2 > < 3 4 > alt  ' => < 1 2 3 4 >
```

### Instances

- `Alt Array`

---

## @plylang/prelude/Alternative

Applicative choice with an empty element (Alternative) and conditional guard.

### Classes

#### `.class Applicative f, Plus f => Alternative f ;`

One constraint brings of, alt, and emptyAlt.

### Instances

- `Alternative Array`

### Words

#### `.def guard ( Alternative f => Bool -- ( f Unit ) ) ;`

Returns unit wrapped in the container when true, or emptyAlt when false.

---

## @plylang/prelude/Applicative

Lifting pure values into type constructors (Applicative), plus append and prepend.

### Classes

#### `.class Apply f => Applicative f ;`

Put one value into the container.

- `.of ( Applicative f => a -- ( f a ) )` — The container of this one value.

### Instances

- `Applicative Array`

### Words

#### `.def append ( Applicative f, Semigroup ( f a ) => ( f a ) a -- ( f a ) ) ;`

The container with this value joined after it.

#### `.def prepend ( Applicative f, Semigroup ( f a ) => ( f a ) a -- ( f a ) ) ;`

The container with this value joined before it.

---

## @plylang/prelude/Apply

Applying wrapped quotations inside containers (Apply), plus lift2, lift3, apFirst, and apSecond.

### Classes

#### `.class Functor f => Apply f ;`

Apply a container of quotations. The quotations are on top.

- `.ap ( Apply f => ( f a ) ( f ( a -- b ) ) -- ( f b ) )` — Each value run with the quotation beside it. The quotations are on top.

### Instances

- `Apply Array`

### Words

#### `.def lift2 ( Apply f => ( f a ) ( f b ) ( a b -- c ) -- ( f c ) ) ;`

Pass two container values, from the bottom upward, to one quotation.
map takes the lower value. ap takes the upper one. The quotation stays uncurried.

#### `.def lift3 ( Apply f => ( f a ) ( f b ) ( f c ) ( a b c -- d ) -- ( f d ) ) ;`

Pass three container values, from the bottom upward, to one quotation.
map takes the first value. ap takes the other two. The quotation stays uncurried.

#### `.def apFirst ( Apply f => ( f a ) ( f b ) -- ( f a ) ) ;`

Keep the lower container's value. The upper container still runs.

#### `.def apSecond ( Apply f => ( f a ) ( f b ) -- ( f b ) ) ;`

Keep the upper container's value. The lower container still runs.

---

## @plylang/prelude/Bifunctor

Mapping over two-parameter type constructors (Bifunctor, mapLeft, mapRight).

### Classes

#### `.class Bifunctor f ;`

Map both parameters. The left quotation is under the right one.

- `.bimap ( Bifunctor f => ( f a c ) ( a -- b ) ( c -- d ) -- ( f b d ) )` — Left quotation under the right one.

### Words

#### `.def mapLeft ( Bifunctor f => ( f a c ) ( a -- b ) -- ( f b c ) ) ;`

Apply a quotation to the left parameter.

#### `.def mapRight ( Bifunctor f => ( f a c ) ( c -- b ) -- ( f a b ) ) ;`

Apply a quotation to the right parameter.

---

## @plylang/prelude/Chain

Sequential composition and flattening of nested containers (Chain, chain, join).

### Classes

#### `.class Apply f => Chain f ;`

Apply a quotation that returns a container, and join the results. The quotation is on top.

- `.chain ( Chain f => ( f a ) ( a -- ( f b ) ) -- ( f b ) )` — The containers the quotation returns, joined into one.

```ply
< 1 > [ dup 10 mul swap <> swap append swap append ] chain  ' => < 1 10 >
```

### Instances

- `Chain Array`

### Words

#### `.def join ( Chain f => ( f ( f a ) ) -- ( f a ) ) ;`

One layer removed. The inner container is the result.

```ply
< < 1 > < 2 3 > > join  ' => < 1 2 3 >
```

---

## @plylang/prelude/Composition

Quotation composition, identity, and currying helpers (compose, id, curry2, curry3).

### Words

#### `.def compose ( ( a -- b ) ( b -- c ) -- ( a -- c ) ) ;`

Runs the lower quotation first and the upper one second.

#### `.def id ( -- ( a -- a ) ) ;`

A quotation that returns its input.

#### `.def curry2 ( ( a b -- c ) -- ( a -- ( b -- c ) ) ) ;`

Split a binary quotation into unary steps, so ap can take one value at a time.

#### `.def curry3 ( ( a b c -- d ) -- ( a -- ( b -- ( c -- d ) ) ) ) ;`

Split a ternary quotation into unary steps, so ap can take one value at a time.

---

## @plylang/prelude/Filterable

Predicate-based selection, splitting, and rejection over containers (Filterable, filter, partition, reject).

### Classes

#### `.class Filterable f ;`

filter keeps values the quotation accepts.
partition leaves the matches below and the rest on top.

- `.filter ( Filterable f => ( f a ) ( a -- Bool ) -- ( f a ) )` — Values the quotation accepts.
- `.partition ( Filterable f => ( f a ) ( a -- Bool ) -- ( f a ) ( f a ) )` — Matches below, the rest on top.

```ply
< 0n 2n > [ 1n lt ] filter     ' => < 0n >
< 0n 2n > [ 1n lt ] partition  ' => < 0n > < 2n >
```

### Instances

- `Filterable Array`

### Words

#### `.def reject ( Filterable f => ( f a ) ( a -- Bool ) -- ( f a ) ) ;`

Drops values the quotation accepts, keeping the rest.

```ply
< 1 2 3 > [ 2 equal ] reject  ' => < 1 3 >
```

---

## @plylang/prelude/Foldable

Left, right, and monadic folds over containers, plus size, isEmpty, sum, product, predicates, reverse, and stable sort.

### Classes

#### `.class Foldable f ;`

fold walks from the left. The initial value sits under the quotation.

- `.fold ( Foldable f => ( f a ) b ( b a -- b ) -- b )` — Walk from the left. The initial value sits under the quotation.

```ply
< 1 2 > 0 [ add ] fold  ' => 3
```

### Instances

- `Foldable Array`

### Words

#### `.def foldr ( Foldable f => ( f a ) b ( a b -- b ) -- b ) ;`

Walk from the right. The initial value sits under the quotation.

```ply
< 1 2 3 > 0 [ sub ] foldr  ' => 2
```

#### `.def foldM ( Monad m, Foldable f => ( f a ) b ( b a -- ( m b ) ) -- ( m b ) ) ;`

Monadic left fold. Threads an accumulator through a monadic quotation.

```ply
< 1 2 > 0 [ add dup inc <> swap append swap append reverse ] foldM  ' => < 3 4 4 5 >
```

#### `.def traverse_ ( Applicative m, Foldable f => ( f a ) ( a -- ( m b ) ) -- ( m Unit ) ) ;`

Run an applicative action for each element in order and discard the results.

```ply
< 1 2 > [ dup <> swap append swap append ] traverse_  ' => < unit unit unit unit >
```

#### `.def size ( Foldable f => ( f a ) -- Num ) ;`

How many elements. An empty structure is 0.

```ply
<> size         ' => 0
< 1 2 3 > size  ' => 3
```

#### `.def isEmpty ( Foldable f => ( f a ) -- Bool ) ;`

True when the structure contains no elements.

```ply
<> isEmpty     ' => true
< 1 > isEmpty  ' => false
```

#### `.def sum ( Number a, Foldable f => ( f a ) -- a ) ;`

Sum of all numeric elements. Empty is zero.

```ply
< 1 2 3 > sum  ' => 6
```

#### `.def product ( Number a, Foldable f => ( f a ) -- a ) ;`

Product of all numeric elements. Empty is one.

```ply
< 2 3 4 > product  ' => 24
```

#### `.def all ( Foldable f => ( f a ) ( a -- Bool ) -- Bool ) ;`

True when every element suits the quotation. An empty structure is true.

```ply
< 1 1 > [ 1 equal ] all  ' => true
< 1 2 > [ 1 equal ] all  ' => false
```

#### `.def any ( Foldable f => ( f a ) ( a -- Bool ) -- Bool ) ;`

True when one element suits the quotation. An empty structure is false.

```ply
< 0 1 > [ 1 equal ] any     ' => true
< 0 0.25 > [ 1 equal ] any  ' => false
```

#### `.def none ( Foldable f => ( f a ) ( a -- Bool ) -- Bool ) ;`

True when no element suits the quotation. An empty structure is true.

```ply
< 0 0.25 > [ 1 equal ] none  ' => true
< 0 1 > [ 1 equal ] none     ' => false
```

#### `.def elem ( Setoid a, Foldable f => ( f a ) a -- Bool ) ;`

True when the upper value equals some element.

```ply
< "a" "b" "c" > "c" elem  ' => true
< "a" "b" "c" > "x" elem  ' => false
```

#### `.def intercalate ( Monoid m, Foldable f => ( f m ) m -- m ) ;`

The pieces joined, with the separator between them. An empty structure is empty.

```ply
< "foo" "bar" "baz" > ", " intercalate  ' => "foo, bar, baz"
< < 1 > < 2 3 > > < 0 0 > intercalate   ' => < 1 0 0 2 3 >
```

#### `.def foldMap ( Monoid m, Foldable f => ( f a ) ( a -- m ) -- m ) ;`

Concat each result, starting from empty.

#### `.def reverse ( Applicative f, Foldable f, Monoid ( f a ) => ( f a ) -- ( f a ) ) ;`

The elements in the opposite order.

```ply
< 1 2 3 > reverse  ' => < 3 2 1 >
```

#### `.def sortOn ( Ord b, Applicative f, Foldable f, Monoid ( f a ) => ( f a ) ( a -- b ) -- ( f a ) ) ;`

The elements ordered by the quotation, using lte on each result.
An equal result keeps the earlier element.

```ply
< < 1 > < 4 5 6 > < 2 3 > > [ size ] sortOn  ' => < < 1 > < 2 3 > < 4 5 6 > >
```

#### `.def sort ( Ord a, Applicative f, Foldable f, Monoid ( f a ) => ( f a ) -- ( f a ) ) ;`

The elements ordered by lte. An equal element keeps the earlier place.

```ply
< 3 1 2 > sort        ' => < 1 2 3 >
< "c" "a" "b" > sort  ' => < "a" "b" "c" >
```

---

## @plylang/prelude/Fractional

Real-valued division and rounding operations (Fractional: fdiv, floor, ceil, round, trunc, recip).

### Classes

#### `.class Number a => Fractional a ;`

Real-valued division and rounding operations.

- `.fdiv ( Fractional a => a a -- a )` — Floating-point division: lower divided by upper.
- `.floor ( Fractional a => a -- a )` — Largest integer value less than or equal to the argument.
- `.ceil ( Fractional a => a -- a )` — Smallest integer value greater than or equal to the argument.
- `.round ( Fractional a => a -- a )` — Nearest integer value.
- `.trunc ( Fractional a => a -- a )` — Integer part obtained by truncating toward zero.

### Instances

- `Fractional Num`

### Words

#### `.def recip ( Fractional a => a -- a ) ;`

Multiplicative reciprocal (1 / x).

---

## @plylang/prelude/Functor

Structure-preserving mapping over containers (Functor, map, flap, void).

### Classes

#### `.class Functor f ;`

Apply a quotation inside the container. The quotation is on top.

- `.map ( Functor f => ( f a ) ( a -- b ) -- ( f b ) )` — The container of results. The quotation is on top.

```ply
< 1 2 > [ 10 mul ] map  ' => < 10 20 >
```

### Instances

- `Functor Array`

### Words

#### `.def flap ( Functor f => a ( f ( a -- b ) ) -- ( f b ) ) ;`

Apply each quotation inside the container to the lower value.

```ply
10 < [ 1 add ] > flap  ' => < 11 >
```

#### `.def void ( Functor f => ( f a ) -- ( f Unit ) ) ;`

Replaces every value inside the container with unit.

```ply
< 1 2 > void  ' => < unit unit >
```

---

## @plylang/prelude/Group

Monoids equipped with an inverse operation (Group, invert).

### Classes

#### `.class Monoid g => Group g ;`

A monoid whose concat has an inverse. No prelude type is an instance.

- `.invert ( Group g => g -- g )` — The value that concats back to empty.

---

## @plylang/prelude/Logical

Boolean algebra operations (Logical: and, or, not, truth, falsity, implies) and the Bool instance.

### Classes

#### `.class Logical a ;`

Conjunction, disjunction, negation, and implication.
truth and falsity are the constants, because true and false are keywords.

- `.and ( Logical a => a a -- a )` — Conjunction.
- `.or ( Logical a => a a -- a )` — Disjunction.
- `.not ( Logical a => a -- a )` — The opposite value.
- `.truth ( Logical a => -- a )` — The constant that and leaves unchanged.
- `.falsity ( Logical a => -- a )` — The constant that or leaves unchanged.

### Instances

- `Logical Bool`

### Words

#### `.def implies ( Logical a => a a -- a ) ;`

The lower value implies the upper one.

---

## @plylang/prelude/Monad

Combined Applicative and Chain constraint (Monad) with the Array instance.

### Classes

#### `.class Applicative m, Chain m => Monad m ;`

One constraint brings both of and chain.

### Instances

- `Monad Array`

---

## @plylang/prelude/Monoid

Semigroups with an identity element (Monoid, empty, whenMonoid) for Str, Unit, Array, and Ordering.

### Classes

#### `.class Semigroup a => Monoid a ;`

The empty value of a semigroup. Concat with empty changes nothing.

- `.empty ( Monoid a => -- a )` — The value concat leaves unchanged.

### Instances

- `Monoid Str`
- `Monoid Unit`
- `Monoid ( Array a )`
- `Monoid Ordering`

### Words

#### `.def whenMonoid ( Monoid m => Bool m -- m ) ;`

Returns the value when the condition holds, or empty otherwise.

```ply
true "hi" whenMonoid   ' => "hi"
false "hi" whenMonoid  ' => ""
```

---

## @plylang/prelude/Number

Numeric arithmetic (Number: add, sub, mul, zero, one, inc, dec, negate, sign, abs) for Int and Num.

### Classes

#### `.class Number a ;`

Ring-like numeric arithmetic: addition, subtraction, multiplication, and identities.

- `.add ( Number a => a a -- a )` — Sum of two numbers.
- `.sub ( Number a => a a -- a )` — Difference: lower minus upper.
- `.mul ( Number a => a a -- a )` — Product of two numbers.
- `.zero ( Number a => -- a )` — Additive identity (0).
- `.one ( Number a => -- a )` — Multiplicative identity (1).

```ply
2n 3n add  ' => 5n
2 1 add    ' => 3
```

### Instances

- `Number Int`
- `Number Num`

### Words

#### `.def inc ( Number a => a -- a ) ;`

Increments a number by one.

#### `.def dec ( Number a => a -- a ) ;`

Decrements a number by one.

#### `.def negate ( Number a => a -- a ) ;`

Additive inverse (-x).

#### `.def sign ( Number a, Ord a => a -- a ) ;`

Sign of a number: -1, 0, or 1.

#### `.def abs ( Number a, Ord a => a -- a ) ;`

Absolute value (non-negative magnitude).

---

## @plylang/prelude/Ord

Total ordering (Ord: lte, lt, gt, gte, min, max, clamp, between, compare) for built-in types and arrays.

### Classes

#### `.class Setoid a => Ord a ;`

A total order. The lower value is compared with the upper one.

- `.lte ( Ord a => a a -- Bool )` — True when the lower value is below the upper one, or they match.

```ply
"bar" "foo" lte  ' => true
```

### Instances

- `Ord Str`
- `Ord Num`
- `Ord Int`
- `Ord Bool`
- `Ord Unit`
- `Ord a => Ord ( Array a )`
- `Ord Ordering`

### Words

#### `.def lt ( Ord a => a a -- Bool ) ;`

True when the lower value is below the upper one.

#### `.def gt ( Ord a => a a -- Bool ) ;`

True when the lower value is above the upper one.

#### `.def gte ( Ord a => a a -- Bool ) ;`

True when the lower value is above the upper one, or they match.

#### `.def min ( Ord a => a a -- a ) ;`

The smaller value. The lower one stays when they match.

```ply
4 2 min  ' => 2
```

#### `.def max ( Ord a => a a -- a ) ;`

The larger value. The upper one stays when they match.

```ply
4 2 max  ' => 4
```

#### `.def clamp ( Ord a => a a a -- a ) ;`

Value, lower bound, then upper bound. A value outside the bounds becomes the nearer bound.

```ply
5 2 4 clamp  ' => 4
```

#### `.def between ( Ord a => a a a -- Bool ) ;`

Value, lower bound, then upper bound. True when the value is within both bounds inclusive.

```ply
3 2 4 between  ' => true
5 2 4 between  ' => false
```

#### `.def compare ( Ord a => a a -- Ordering ) ;`

Compares two values, returning LT, EQ, or GT.

```ply
5 2 compare  ' => GT
```

---

## @plylang/prelude/Plus

Identity element for Alt (Plus, emptyAlt, oneOf) with the Array instance.

### Classes

#### `.class Alt f => Plus f ;`

The value that loses to every other one. alt with it changes nothing.

- `.emptyAlt ( Plus f => -- ( f a ) )` — The value that loses. alt with it changes nothing.

### Instances

- `Plus Array`

### Words

#### `.def oneOf ( Foldable t, Plus f => ( t ( f a ) ) -- ( f a ) ) ;`

Folds with alt, starting from emptyAlt.
Maybe keeps the first Just. Array appends every piece, lower first.

```ply
< < 1 > <> < 2 3 > > oneOf  ' => < 1 2 3 >
```

---

## @plylang/prelude/Remainder

Truncated (quotRem, quot, rem) and floored (divMod, div, mod) division with remainder for Int and Num.

### Classes

#### `.class Number a => Remainder a ;`

Euclidean and truncated integer division with remainder.

- `.quotRem ( Remainder a => a a -- a a )` — Quotient and remainder truncated toward zero.
- `.divMod ( Remainder a => a a -- a a )` — Quotient and remainder floored toward negative infinity.

```ply
-7n 3n quotRem  ' => -2n -1n
-7n 3n divMod   ' => -3n 2n
```

### Instances

- `Remainder Int`
- `Remainder Num`

### Words

#### `.def quot ( Remainder a => a a -- a ) ;`

Quotient truncated toward zero.

```ply
-7.5 2 quot  ' => -3
```

#### `.def rem ( Remainder a => a a -- a ) ;`

Remainder of truncated division (shares sign with dividend).

```ply
-7.5 2 rem  ' => -1.5
```

#### `.def div ( Remainder a => a a -- a ) ;`

Quotient floored toward negative infinity.

```ply
-7.5 2 div  ' => -4
```

#### `.def mod ( Remainder a => a a -- a ) ;`

Remainder of floored division (shares sign with divisor).

```ply
-7.5 2 mod  ' => 0.5
```

---

## @plylang/prelude/Semigroup

Associative concatenation (Semigroup, concat) for Str, Unit, Array, and Ordering.

### Classes

#### `.class Semigroup a ;`

Join the lower value with the upper one.

- `.concat ( Semigroup a => a a -- a )` — The lower value joined with the upper one.

```ply
"foo" "baz" concat      ' => "foobaz"
< 1 2 > < 3 4 > concat  ' => < 1 2 3 4 >
```

### Instances

- `Semigroup Str`
- `Semigroup Unit`
- `Semigroup ( Array a )`
- `Semigroup Ordering`

---

## @plylang/prelude/Setoid

Value equality (Setoid, equal, notEqual) for built-in types, Ordering, and Array.

### Classes

#### `.class Setoid a ;`

Decide whether two values are equal.

- `.equal ( Setoid a => a a -- Bool )` — True when the two values match.

### Instances

- `Setoid Str`
- `Setoid Num`
- `Setoid Int`
- `Setoid Bool`
- `Setoid Unit`
- `Setoid a => Setoid ( Array a )`
- `Setoid Ordering`

### Words

#### `.def notEqual ( Setoid a => a a -- Bool ) ;`

True when the two values do not match.

```ply
1 2 notEqual  ' => true
2 2 notEqual  ' => false
```

---

## @plylang/prelude/Show

Human-readable text conversion (Show, show) for built-in types, Ordering, and Array.

### Classes

#### `.class Show a ;`

Render a value as text.

- `.show ( Show a => a -- Str )` — The text of this value.

```ply
< 1 2 > show  ' => "< 1 2 >"
```

### Instances

- `Show Str`
- `Show Num`
- `Show Int`
- `Show Bool`
- `Show Unit`
- `Show a => Show ( Array a )`
- `Show Ordering`

---

## @plylang/prelude/Traversable

Effectful in-order traversal and sequencing over containers (Traversable, traverse, sequence) with a stack-safe Array instance.

### Classes

#### `.class Foldable f, Functor f => Traversable f ;`

Visit each value with a quotation that returns an applicative result, and collect those results in order.

- `.traverse ( Traversable f, Applicative m => ( f a ) ( a -- ( m b ) ) -- ( m ( f b ) ) )` — Each value visited by a quotation that returns an applicative result. The results stay in order.

```ply
< < 1 2 > < 3 4 > > [] traverse  ' => < < 1 3 > < 1 4 > < 2 3 > < 2 4 > >
```

### Instances

- `Traversable Array`

### Words

#### `.def sequence ( Applicative f, Traversable t => ( t ( f a ) ) -- ( f ( t a ) ) ) ;`

The applicative of the traversable. The inner values stay in order.

```ply
< < 1 2 > < 3 4 > > sequence  ' => < < 1 3 > < 1 4 > < 2 3 > < 2 4 > >
```

---

## @plylang/prelude/Types

Ordering sum type (LT, EQ, GT) and runtime type-check instances for built-in types.

### Types

#### `.data Ordering | LT | EQ | GT ;`

LT is below EQ. EQ is below GT.

### Instances

- `Nullary Str`
- `Nullary Num`
- `Nullary Int`
- `Nullary Bool`
- `Nullary Unit`
- `Unary Array`

