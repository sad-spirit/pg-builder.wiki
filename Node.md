# `Node` and `NodeList` classes

`\sad_spirit\pg_builder\Node` is a base class for all AST nodes. Its descendant `\sad_spirit\pg_builder\NodeList` is a base class for nodes representing lists in SQL expressions (e.g. list of columns returned by a `SELECT` or list of tables in `FROM`).

## Common `Node` API

Note that all relative class names below assume `\sad_spritit\pg_builder\` prefix, which is omitted for readability. 

`Node` implements magic `__get()` / `__set()` / `__isset()` methods allowing access to its child nodes as properties. It also implements `__sleep()` and `__wakeup()` serialization helpers to support [caching itself](caching) and magic `__clone()` method that performs deep cloning of child nodes.

Nodes in the AST keep track of their parent nodes and can only be a child of one parent. This means that if you want to copy some node from one branch of the AST to the other, you actually need to clone it. Otherwise the result might be unexpected,
```PHP
use sad_spirit\pg_builder\StatementFactory;

$factory = new StatementFactory();

/* @var $select \sad_spirit\pg_builder\SetOpSelect */
$select = $factory->createFromString(
    'select foo_id, title, description, pub_date from foosourse union all select bar_id from barsource'
);
// let's copy the field list to the second argument of union
foreach ($select->left->list as $k => $v) {
    if ($k > 0) {
        $select->right->list[] = $v;
    }
}

echo $factory->createFromAST($select)->getSql();
``` 
will print
```SQL
select foo_id
from foosourse
union all
select bar_id, title, description, pub_date
from barsource
```
If you change the assignment in the loop to read `$select->right->list[] = clone $v;` the result will be
```SQL
select foo_id, title, description, pub_date
from foosourse
union all
select bar_id, title, description, pub_date
from barsource
``` 

`getParentNode(): Node|null` will return the node containing the current, if there is one.

Usually you work with node's children through exposed properties, but there are two special methods that allow working with any child:
* `replaceChild(Node $oldChild, Node $newChild): Node|null` - Replaces the child Node with another one. Returns `$newChild` in case of successful replace, `null` otherwise.
* `removeChild(Node $child): Node|null` - Removes the child `Node` (actually tries to store a null in a relevant property). Returns `$child` in case of successful removal, `null` otherwise.

These methods are useful for applications that transform AST: e.g. when [`ParameterWalker` class](walkers) needs to replace a node for a named parameter `:foo` with a node for a positional parameter `$1` it just calls `replaceChild()` on the `Parameter`'s parent node. It doesn't care about that node's type and doesn't know to what property of the parent the `Parameter` node is mapped.

`Node` defines a double-dispatch `dispatch(TreeWalker $walker): mixed` method. It is overridden in subclasses to call a specific method of `TreeWalker` used to process the current subclass of `Node`.

## Common `NodeList` API

`NodeList` implements [`IteratorAggregate`](http://www.php.net/manual-lookup.php?pattern=IteratorAggregate), [`Countable`](http://www.php.net/manual-lookup.php?pattern=Countable), and [`ArrayAccess`](http://www.php.net/manual-lookup.php?pattern=ArrayAccess) SPL interfaces, its instances behave like typed arrays, allowing only objects of specific class or implementing specific interfaces as their elements. Most of the lists in the package, with the notable exception of `nodes\lists\FunctionArgumentList` inherit from its subclass `nodes\lists\NonAssociativeList` which also disallows non-numeric array indexes.

There are two additional methods
* `merge(...$args)` - Merges one or more lists with the current one.
* `replace($array)` - Replaces the elements of the list with the given ones.

Note lack of typehints in method signatures, in most cases they will also allow strings as arguments, those will be processed by `Parser` if one is available.

### `Parseable` and `ElementParseable` interfaces

`Parseable` interface defines one static method
* `static createFromString(Parser $parser, string $sql): self` - Parses the SQL returning an AST for the relevant element.

Classes implementing this interface allow string arguments for `merge()` and `replace()` calls.

`ElementParseable` interface defines one method
* `createElementFromString($sql): Node` - Parses the SQL for a list element, returning the AST for it.

Classes implementing this interface allow string arguments for `offsetSet()` and consequently for array offset assignment.

```PHP
$select->list->merge('foo.id as foo_id, bar.title as bar_title');

$select->list[] = 'baz.*';
```

If you want to add several elements to the list at once, one `merge()` call with a string argument will be cheaper in terms of overhead than several assignments with string arguments.

### `NodeList` subclasses

The following subclasses of `NodeList` appear as properties of [`Statement`](Statement) objects: 

`NodeList` subclass|Allowed elements|Implements `Parseable`?|Implements `ElementParseable`?
-------------------|----------------|-----------------------|------------------------------
`nodes\lists\ExpressionList`|objects implementing `nodes\ScalarExpression`|Yes|Yes
`nodes\lists\FromList`|instances of `nodes\range\FromElement`|Yes|Yes
`nodes\lists\GroupByList`|objects implementing `nodes\ScalarExpression` or instances of `nodes\group\GroupByElement`|Yes|Yes
`nodes\lists\LockList`|instances of `nodes\LockingElement`|Yes|Yes
`nodes\lists\OrderByList`|instances of `nodes\OrderByElement`|Yes|Yes
`nodes\lists\RowList`|instances of `nodes\expressions\RowExpression`|Yes|Yes
`nodes\lists\SetClauseList`|instances of `nodes\SingleSetClause` or `nodes\MultipleSetClause`|Yes|Yes
`nodes\lists\SetTargetList`|instances of `nodes\SetTargetElement`|Yes|Yes
`nodes\lists\TargetList`|instances of `nodes\TargetElement` or `nodes\Star`|Yes|Yes
`nodes\lists\WindowList`|instances of `nodes\WindowDefinition`|Yes|Yes
`nodes\WithClause`|instances of `nodes\CommonTableExpression`|Yes|Yes
