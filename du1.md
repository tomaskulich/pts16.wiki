### DU1

#### Part 1
create a simulated store using in-memory DB (iDB later). Implement the functions

```
create_product(id, name, price)
```
  - creates the record describing a new product

```
modify_product(id, new_name = None, new_price = None)
```
  - modifies existing product, name and/or price may change

```
delete product (id)
```
  - deletes existing product

```
buy(ids)
```
  - creates the record describing the transaction in which bustomer buys products with given ids.
    Note that `buy` should capture the actual price and name of the product, no matter how these
    change later.


#### Part 2

finally, we'd like the method 'summary' run daily. This method sums up, how much money the customers
spent in the given day. Since this processing may require a lot of time, we'd like this to be
computed asynchronously, (in the separate thread) and then atomicaly written into the DB. 

#### Part 3
Test your implementation.

#### Notes
- use Python 3
- use `pyrsistent` module to get persistent data structures.
- you can put mutable objects into the `pyrsistent` data structures, but do not modify them
  afterwards
- to simulate that `summary` takes a long time, sleep a few ms after processing each `buy` record
- in the whole design, there should be only few mutable things: most notably, the DB itself should
  be a reference to one `PMap` (or `PVector`) object. In other words, if
  anyone grasp the reference to the value of DB, the value itself stays deeply immutable until it is garbage
  collected
- when submitting a DB transaction, put this into (correctly synchronized) queue. Let (only) the main
  thread read the operations from the queue and apply the transformation on the DB. In other words,
  only one (main) thread is allowed to change DB pointer such that it points to the new state.






