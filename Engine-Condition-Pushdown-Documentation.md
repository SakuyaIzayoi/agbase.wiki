This article is technically specific to MariaDB, but a majority of it will
function the exact same in MySQL storage engines as well.

# What is Engine Condition Pushdown

When a SELECT query is called on a table by a client, the query is sent to the
SQL server, and the server will ask the Table's storage engine for the relevant
rows. The rows are sent to the server, and the server filters out the requested
rows based on the query's conditions (i.e. WHERE clause).

This can cause performance issues if every single row of a fairly large table
need to be sent back to the SQL server, so if there could be some mechanism for
filtering out the rows in the SELECT query based on the WHERE clause _in
engine_, this could drastically reduce the number of rows sent back to the
server.

This is where engine condition pushdown comes in. When ECP is enabled in the SQL
optimizer, the WHERE clause of the SELECT query will be _pushed down_ to the
storage engine, allowing the storage engine to selectively filter out the rows
relevant to the query.

This becomes especially relevant when the querying client and the database live across a network. Minimizing the number of rows that need to be sent to the client is an important optimization case. This is why distributed database storage engines and meta-storage engines (like SPIDER) are using ECP.

Engine Condition Pushdown only works on numerical or string constants.

## Activating ECP

Engine Condition Pushdown must be enabled in the SQL server's optimizer before
it will take effect.

### MySQL

* At runtime:

  ```
  SET optimizer_switch='engine_condition_pushdown=on';
  ```

* In _my.cnf_:

  ```
  [mysqld]
  optimizer_switch=engine_condition_pushdown=on
  ```

### MariaDB

Configured the same as MySQL, however note the caveat in the **Notes** section of
this document.

---

## Pushdown to Engine Level

> For the purposes of this document, we will pretend that the storage engine we
> are using is called "pushbase". Source files and method prefixes will follow
> the pattern `ha_pushbase`

The magic happens at the Storage Engine level with the method
`ha_engine::cond_push()`. This method is called when the storage engine
recieves the condition from the server. It is up to the storage engine designer
to operate on this condition variable, parse the type of condition it is using
MSYS's **Item** class, and create a row filter to use in `rnd_next()`.

## Engine Specific Requirements

If the engine condition pushdown is a required feature for proper operation of
the storage engine (as it is with the **Sphinx** engine), you may set the
table flag **HA\_MUST\_USE\_TABLE\_CONDITION\_PUSHDOWN** in the engine's
`table_flags()`. This will override any optimizer settings to enable the usage
of ECP.

## Pushed Condition Workflow

How the programmer uses this condition variable is up to them. A typical
workflow for filtering using the pushed condition might look like this:

**Receive Condition** -> **Create Condition Tree** -> **Walk Condition Tree In
`rnd_next()`** -> **Send Filtered Rows to SQL Server**

### Pushable Conditions and Tables

Each table receives its own pushed condition, separate from the other parts of
the query. For example, for the query:

```
SELECT * FROM ship, cargo WHERE ship.displacement > 2000 AND cargo.tonnage > 500
AND ship.cargoid = cargo.cargoid;
```

The _ship_ table would receive the condition **(ship.displacement > 2000)**, and
the _cargo_ table would receive **(cargo.tonnage > 500)**. Neither table would recieve
the join condition **(ship.cargoid = cargo.cargoid)** because it is not a condition
comparing a column versus a constant.

## Pushed Condition Data Structures

Here is a code stub for `ha_pushbase::cond_push()`

```
const COND *ha_agbase::cond_push(const COND *cond) {
  DBUG_ENTER("ha_pushbase::cond_push")
  DBUG_RETURN(NULL);
}
```

Implementing engine condition pushdown is as simple as unraveling the `cond`
argument variable and using the contained conditions to generate a filter
that will filter out the rows we want to send back to the SQL server.

Now how are the conditions stored inside this variable? Let's look at this
function in `item_func.h`:

```
void Item_func::traverse_cond(Cond_traverser traverser, void *argument,
                              traverse_order order)
```

The conditions are stored in the `COND*` variable as a tree structure. The first
argument `Cond_traverser traverser` is a function pointer to the function that
will be called on each node of the tree structure. `void *argument` is a void
pointer that allows you to pass in whatever context structure you like, and
`traverse_order order` is one of:

| Order |
| --- |
| `Item::PREFIX` |
| `Item::POSTFIX` |

Choosing one or the other will allow you to choose between a Polish or
Reverse-Polish ordering of conditions.

An example usage of the above `Item_func::traverse_cond()` would be to pass in
(via `void *argument`) a pointer to a vector, and store them in the vector for
further processing into a row filter function.

The `Cond_traverser` function must have a prototype like this:

```
void traverser_function(const Item *item, void *args)
```

The function can be named at your discretion, but it must have the same return
type `void` and parameter types `const Item *` and `void *`

The `const Item*` pointer that the function receives is of supertype `Item`, so
figuring out what subtype it actually is can be done with `item->type()`. If the
`Item` is of type `Item_func*`, you can find it's _functype_ with
`itemfunc->functype()`. A table of some example _functype_s can be found below.

| Comparison | Condition |
| --- | --- |
| `EQ_FUNC` | `COND_AND_FUNC`
| `GE_FUNC` | `COND_OR_FUNC`
| `GT_FUNC` |
| `LT_FUNC` |
| `LE_FUNC` |

There are functypes for all comparisons such as `<` and `<=` that are handled by
SQL. `COND_AND_FUNC` and `COND_OR_FUNC` create the branching structures of the
internal condition tree.

### Condition Tree Structure Examples

Given the query:

```
SELECT * FROM ship WHERE displacement > 2000 and name = 'SS President Wilson'
```

The condition _Item_s will be in this order:

`Item_cond -> Item_func -> Item_field -> Item_int -> Item_func -> Item_field ->
Item_string -> NULL`

One method of using these for ECP is to construct a row filter using a condition
tree, so in `rnd_next()` we check each row against the row filter, and if it
accepts, pack the row as we normally do in `rnd_next()`, else discard the row
information and continue to the next.

## Notes

* In version `10.1` of MariaDB, the `engine_condition_pushdown` value for the
  `@@optimizer_switch` flag is deprecated. You must enable the table feature
  `require_engine_condition_pushdown` in the engine source in order for ECP to function.
  [(Source)](https://mariadb.atlassian.net/browse/MDEV-6513)

## Recommended Reading

* [Engine Condition Pushdown by August Quint](https://augustq.blogspot.com/2014/01/where.html)
  * Very good step-by-step example of how to utilize the pushed condition in an
  example engine.
* [Engine Condition Pushdown Optimization by MySQL](https://dev.mysql.com/doc/refman/5.7/en/condition-pushdown-optimization.html)
