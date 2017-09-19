# Parsing the SQL

Parsing is done by `\sad_spirit\pg_builder\Parser` class backed by `\sad_spirit\pg_builder\Lexer`. The latter splits the SQL string into tokens, the former goes over the tokens building the Abstract Syntax Tree. This section deals with using these classes, there is also one dealing with [implementation details](internals).

## `Lexer` class

The class has only one public method `tokenize(string $sql): \sad_spirit\pg_builder\TokenStream` which tokenizes the input string. Usually you don't need to call it yourself as it is automatically called by `Parser` when a string is passed to any of its `parseSomething()` methods.

You may need to set options via `Lexer`'s constructor, however:
* `'standard_conforming_strings'` - has the same meaning as [postgresql.conf parameter](https://www.postgresql.org/docs/current/static/runtime-config-compatible.html#RUNTIME-CONFIG-COMPATIBLE-VERSION) of the same name: when `true` (default), then backslashes in `'...'` strings are treated literally, when `false` they are treated as escape characters. Backslashes in `e'...'` strings are always treated as escape characters, of course.
* `'ascii_only_downcasing'` - when `true` (default) only ASCII letters in unquoted identifiers will be converted to lower case, when `false` all letters (according to current mbstring encoding / locale). Only should be set to `false` for single-byte encodings when using unquoted non-ASCII identifiers.

```PHP
use sad_spirit\pg_builder\Lexer;

$strings = <<<TEST
'foo\\\\bar' e'foo\\\\bar'
TEST;

$lexerStandard = new Lexer(array(
    'standard_conforming_strings' => true
));

$lexerNonStandard = new Lexer(array(
    'standard_conforming_strings' => false
));

echo $lexerStandard->tokenize($strings)
     . "\n\n"
     . $lexerNonStandard->tokenize($strings);
```  
will output
```
string literal 'foo\\bar' at position 0
string literal 'foo\bar' at position 11
end of input

string literal 'foo\bar' at position 0
string literal 'foo\bar' at position 11
end of input
```

## `Parser` class

`Parser` constructor accepts an instance of `Lexer` and an instance of a class implementing `CacheItemPoolInterface` from [PSR-6](http://www.php-fig.org/psr/psr-6/).

The `setOperatorPrecedence(string $precedence)` where `$precedence` is either `Parser::OPERATOR_PRECEDENCE_PRE_9_5` or `Parser::OPERATOR_PRECEDENCE_CURRENT` can be used to configure [operator precedence](https://www.postgresql.org/docs/current/static/sql-syntax-lexical.html#SQL-PRECEDENCE). `getOperatorPrecedence(): string` method returns the current setting. Main differences are lower precedence of non-strict inequality operators and `IS ...` clauses in 9.5+.

An (artificial) example of precedence changes in Postgres is  
```SQL
select false = true is null;
```
which will yield `true` in pre-9.5 Postgres: `IS NULL` has higher precedence than equality and expression is parsed as
```SQL
select false = (true is null);
```
but will yield `false` in 9.5 and later, as the expression will be understood as
```SQL
select (false = true) is null;
```

Precedence will be configured based on server version if using [`StatementFactory`](StatementFactory), but can be configured manually for backward / forward compatibility.

### `parseSomething()` methods

All `Parser` methods that have `parse` prefix and process (parts of) SQL statements are overloaded via `__call()` magic method. It contains code for calling `Lexer` and using cache if available and later calls a protected method doing actual parsing work. A couple of such methods: 
* `parseStatement(string|TokenStream $input): Statement` - parses a complete SQL statement. Used internally by [`StatementFactory::createFromString()`](StatementFactory).  
* `parseTypeName(string|TokenStream $input): nodes\TypeName` - parses a type name. Used by [`converters\ParserAwareTypeConverterFactory`](queries) so that it can handle any type name Postgres itself can. 

Other methods are used internally by `Node` subclasses that accept strings for their properties or array offsets.
