# `StatementFactory` helper class

`sad_spirit\pg_builder\StatementFactory` is, as its name implies, a class that is used for creating statements. It also takes care of properly configuring objects needed to create these statements based on current PostgreSQL connection, if one is available.



## Setup methods

* `__construct(Connection $connection = null, Parser $parser = null)` - `$connection` here is an instance of [`Connection`](/sad-spirit/pg-wrapper/wiki/Connection) from `sad_spirit/pg_wrapper` package. If it is provided its properties will be used for configuring instances of `Parser` and `SqlBuilderWalker` created by `StatementFactory`.
* `getParser(): Parser` - Returns the `Parser` for converting SQL fragments to ASTs. If the parser was not provided to constructor it will be created here, using `Connection` (if available) for setting additional options.
* `setBuilder(TreeWalker $builder)` - Sets the SQL builder object used by `createFromAST()`
* `getBuilder(): TreeWalker` - Returns the SQL builder object. If not explicitly set by `setBuilder()`, an instance of `SqlBuilderWalker` with options depending on `Connection` (if available) will be created.

Generally you only need to provide a `Connection` instance to constructor. `StatementFactory` will create `Parser` and `SqlBuilderWalker` itself setting them up the following way:
* `Parser` will reuse the metadata cache used by `Connection` for caching ASTs.
* If the `Connection` connects to pre-9.5 server, `Parser` will use pre-9.5 [operator precedence](https://www.postgresql.org/docs/current/static/sql-syntax-lexical.html#SQL-PRECEDENCE) and `SqlBuilderWalker` will add parentheses in compatibility mode, so that generated expressions will behave the same way on all versions on Postgres.
* If the `Connection` connects to 9.5+ server, `Parser` will use current operator precedence and `SqlBuilderWalker` will only add parentheses needed for running on 9.5+.
* `Lexer` instance used by `Parser` will follow server's [`standard_conforming_strings` setting](https://www.postgresql.org/docs/current/static/runtime-config-compatible.html#RUNTIME-CONFIG-COMPATIBLE-VERSION).

Of course, you may want to mix and match and use e.g. `Parser` with current operator precedence but `SqlBuilderWalker` adding parentheses in compatibility mode. In this case you'll have to provide the objects yourself:
```PHP
use sad_spirit\pg_builder\StatementFactory,
    sad_spirit\pg_builder\Parser,
    sad_spirit\pg_builder\Lexer,
    sad_spirit\pg_builder\SqlBuilderWalker;

$parser = new Parser(new Lexer());
$parser->setOperatorPrecedence(Parser::OPERATOR_PRECEDENCE_CURRENT);

$factory = new StatementFactory(null, $parser);
$factory->setBuilder(new SqlBuilderWalker(array(
    'parentheses' => SqlBuilderWalker::PARENTHESES_COMPAT
)));

echo $factory->createFromAST($factory->createFromString(
    "select j from jsontable where j->>'space' <= j->>'node'"
))->getSql();
```
outputting 
```SQL
select j
from jsontable
where j ->> 'space' <= (j ->> 'node')
``` 
(note the added parentheses).

## Conversion methods

These use `Parser` and `SqlBuilderWalker` to convert query from SQL string to AST and back:

* `createFromString(string $sql): Statement` - Creates an AST representing a complete statement from SQL string. Returns an instance of [`Statement`](Statement) subclass, already having a instance of [`Parser`](parsing) added to it (so it can accept strings as query parts). Throws [`SyntaxException`](exceptions) on parse failure.
* `createFromAST(Statement $ast): NativeStatement` - Creates an object containing SQL statement string and parameter mappings from AST. The returned [`NativeStatement`](queries) object can be [easily cached](caching) to prevent re-running expensive parsing and building operations.

## Creating `Statement`s

The following methods are wrappers around `Statement` subclasses' constructors:

* `delete(string|nodes\range\UpdateOrDeleteTarget $from): Delete` - Creates a `DELETE` statement object. This method accepts a string unlike `Delete`'s constructor and the resultant object has `Parser` already added.
* `insert(string|nodes\QualifiedName|nodes\range\InsertTarget $into): Insert` - Creates an `INSERT` statement object. This method accepts a string unlike `Insert`'s constructor and the resultant object has `Parser` already added.
* `select(string|array|nodes\lists\TargetList $list, string|array|nodes\lists\FromList $from = null): Select` - Creates a `SELECT` statement object. Arguments can be strings or arrays of strings and the resultant object has `Parser` already added.
* `update(string|nodes\range\UpdateOrDeleteTarget $table, string|array|nodes\lists\SetClauseList $set): Update` - Creates an `UPDATE` statement object. Arguments can be strings, `$set` can be an array of strings and the resultant object has `Parser` already added.
* `values(string|array|nodes\lists\RowList $rows): Values` - Creates a `VALUES` statement object. Argument can be a string or an array of strings and the resultant object has `Parser` already added.
