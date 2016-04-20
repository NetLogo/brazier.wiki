## array

#### all :: forall t. (t -> Boolean) -> Array t -> Boolean

Whether or not the predicate (first argument) holds for all values within the array (second argument)

#### contains :: forall t. t -> Array t -> Boolean

Whether or not the array (second argument) contains the first argument

#### countBy :: forall t. (t -> String) -> Array t -> Object Number

Partitions the array (second argument) into a dictionary of keys (from mapping the values using the first argument) to the number of items that mapped in that way

#### difference :: forall t. Array t -> Array t -> Array t

A copy of the first array with the items of the second array removed from it

#### exists :: forall t. (t -> Boolean) -> Array t -> Boolean

Whether or not any item within the array (second argument) meets the criteria of the first argument

#### filter :: forall t. (t -> Boolean) -> Array t -> Array t

A copy of the second argument with only the items that meet the criteria of the first argument

#### find :: forall t. (t -> Boolean) -> Array t -> t

The first item within the array (second argument) that meets the criteria of the first argument; `undefined` if no such thing can be found

#### findIndex :: forall t. (t -> Boolean) -> Array t -> Number

The first index at which an item in the array (second argument) meets the criteria of the first argument; `undefined` if no such thing can be found

#### flatMap :: forall t u. (t -> Array u) -> Array t -> Array u

Functionally, a copy of the array (second argument) with each item mapped according to the first argument, and then subjected to a one-level flattening; equivalent to a monadic `bind` operation

#### flattenDeep :: forall t u. Array t -> Array u

A deep flattening of the argument, such that it has no elements that are arrays

#### foldl :: forall t u. (u,t -> u) -> u -> Array t -> u

A left fold of the array (third argument), such that the first argument is applied to each item of the array, from left to right, building an accumulator that is initialized to the value of the second accumulator

#### forEach :: forall t. (t -> ()) -> Array t -> ()

The unit value, but not before running the function (first argument) on each element of the array (second argument) sequentially

#### head :: forall t. Array t -> t

The first item of the array; `undefined` if an empty array

#### headAndTail :: forall t. Array t -> (t, Array t)

A pair of the first item of the array (`undefined` if an empty array) and an array of all other items in the array (an empty array if the array is empty)

#### isEmpty :: forall t. Array t -> Boolean

Whether or not the input array contains any elements

#### last :: forall t. Array t -> t

The last item of the array; `undefined` if an empty array

#### length :: forall t. Array t -> Number

The number of items in the input array

#### map :: forall t u. (t -> u) -> Array t -> Array u

A copy of the array (second argument) with the first argument applied to each item

#### maxBy :: forall t. (t -> Number) -> Array t -> t

The item of the array that generates the largest number when the first argument is applied to it; `undefined` if an empty array

#### sortBy :: forall t. (t -> Comparable) -> Array t -> Array t

A copy of the array (second) argument, sorted from least to greatest by the criteria given by the first argument

Note: `Comparable` includes all values for which the standard JavaScript comparison operators are defined

#### sortedIndexBy :: forall t. (t -> Comparable) -> Array t -> t -> Number

The lowest index at which the item (third argument) can be inserted into the array (second argument) while stay maintaining the sort order, as defined by the sorting function (first argument)

Note: Assumes that the array is already sorted in terms of the sorting function

Note: `Comparable` includes all values for which the standard JavaScript comparison operators are defined

#### tail :: forall t. Array t -> Array t

A sequential array of all items of the input array but the first item

#### toObject :: forall t. Array (String, t) -> Object t

Treating each pair in the input array as a key-value pair, an object composed from mapping each of those keys to its corresponding pair

#### unique :: forall t. Array t -> Array t

A copy of the input array with each of the duplicate items removed

#### uniqueBy :: forall t u. (t -> u) -> Array t -> Array t

A copy of the input array with each of the duplicate items removed, where identity is defined for each item by applying it to the first argument

#### zip :: forall t u. Array t -> Array u -> Array (t, u)

An array where each item at index *n* is the *n*th item of the first array, paired with the *n*th item of the second array, where the maximum *n* is the lowest maximum *n* between the two arrays; items in either array that are at indexes above the maximum *n* are dropped

## equals

#### arrayEquals :: forall t. Array t -> Array t -> Boolean

Whether or not the two arguments are (deep) equivalent

#### booleanEquals :: Boolean -> Boolean -> Boolean

Whether or not the two arguments are equivalent

#### eq :: Any -> Any -> Boolean

Whether or not the two arguments are (deep) equivalent

#### numberEquals :: Number -> Number -> Boolean

Whether or not the two arguments are equivalent

#### objectEquals :: forall t. Object t -> Object t -> Boolean

Whether or not the two arguments are (deep) equivalent

#### stringEquals :: String -> String -> Boolean

Whether or not the two arguments are equivalent

## function

#### flip :: forall (t -> u -> v) -> (u -> t -> v)

The input binary function with its two arguments flipped in order

#### id :: forall t. t -> t

The value passed in

#### pipeline :: forall t. (t -> t)* -> (t -> t)

A function that is the left-to-right composition of all functions passed as arguments

## number

#### plus :: Number -> Number -> Number

The sum of the two arguments

#### rangeTo :: Number -> Number -> Array Number

The sequence of numbers from the first argument up to (and including) the second argument

#### rangeUntil :: Number -> Number -> Array Number

The sequence of numbers from the first argument up to (but **not** including) the second argument

## object

#### clone :: forall t. Object t -> Object t

A shallow copy of the input object

#### keys :: Object _ -> Array String

The enumerable field names of the input object

#### pairs :: forall t. Object t -> Array (String, t)

The key-value pairs of all enumerable entries in the input object

#### values :: forall t. Object t -> Array t

The enumerable field values of the input object

## type

#### isArray :: Any -> Boolean

Whether or not the input is an array

#### isBoolean :: Any -> Boolean

Whether or not the input is a boolean

#### isFunction :: Any -> Boolean

Whether or not the input is a function

#### isNumber :: Any -> Boolean

Whether or not the input is a number

#### isObject :: Any -> Boolean

Whether or not the input is an object

#### isString :: Any -> Boolean

Whether or not the input is a string