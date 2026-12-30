---
title: "New in Doctrine MongoDB ODM 2.18 and DoctrineMongoDBBundle 5.7"
authorName: Jérôme Tamarelle
authorEmail: jerome.tamarelle@mongodb.com
permalink: /2026/12/28/new-in-mongodb-odm-2.18.html
---

[Doctrine MongoDB ODM 2.18.0](https://github.com/doctrine/mongodb-odm/releases/tag/2.18.0)
and [DoctrineMongoDBBundle 5.7.0](https://github.com/doctrine/DoctrineMongoDBBundle/releases/tag/5.7.0)
have been released. Both now require PHP 8.2. Here are the  features we
think you will use the most.

## Pagination

*Contributed by [Andreas Braun](https://github.com/alcaeus) in
[#2992](https://github.com/doctrine/mongodb-odm/pull/2992).*

Most applications list documents page by page, but until now the ODM left it
to you to build the pages. You had to add `skip()` and
`limit()` yourself and run a separate count query, or use a library like Pagerfanta.

ODM 2.18 adds 4 paginators. Offset paginators take a page number and return
the number of pages when you count them:

```php
use Doctrine\ODM\MongoDB\Pagination\QueryOffsetPaginator;

$queryBuilder = $dm->createQueryBuilder(User::class)
    ->field('status')->equals('active')
    ->sort('createdAt', 'desc');

$paginator = new QueryOffsetPaginator($queryBuilder, page: 2, perPage: 20);

foreach ($paginator as $user) {
    // the 20 users of the second page
}

$pageCount = count($paginator);
```

Cursor paginators start after the value of the last item of the previous page.
Each page costs the same, whatever its position, which makes them a good fit
for infinite scrolling and APIs:

```php
use Doctrine\ODM\MongoDB\Pagination\QueryCursorPaginator;

$paginator = new QueryCursorPaginator($queryBuilder, after: $lastUserId, perPage: 20);
```

`AggregationOffsetPaginator` and `AggregationCursorPaginator` do the same for
aggregation pipelines. The paginators clone the builder, so the original one
is never modified. Read the
[pagination documentation](https://www.doctrine-project.org/projects/doctrine-mongodb-odm/en/2.18/reference/pagination.html)
to choose between the two styles.

## Sort with the `SortDirection` enum

*Contributed by [Jérôme Tamarelle](https://github.com/GromNaN) in
[#3048](https://github.com/doctrine/mongodb-odm/pull/3048).*

PHP 8.6 introduces a global `SortDirection` enum, also available on older PHP
versions through `symfony/polyfill-php86`. The ODM now accepts it everywhere a
sort order is expected: in `findBy()`, in the query builder, in the aggregation
builder and in update operators:

```php
$users = $repository->findBy(
    ['status' => 'active'],
    ['createdAt' => SortDirection::Descending],
);

$queryBuilder->sort('name', SortDirection::Ascending);
```

The `asc`/`desc` strings and `1`/`-1` integers keep working.

Invalid sort values are now detected earlier. Before, a typo like `'dsc'` was
sent to the server by the query builder, which failed with an unclear error,
and the aggregation builder silently turned it into a descending sort. Now
both throw an `InvalidArgumentException` that names the field and the invalid
value.

## Custom field types as services with `#[AsFieldType]`

*Contributed by [Jérôme Tamarelle](https://github.com/GromNaN) in
[#2966](https://github.com/doctrine/mongodb-odm/pull/2966) and
[DoctrineMongoDBBundle#963](https://github.com/doctrine/DoctrineMongoDBBundle/pull/963).*

Custom field types used to live in a global static registry, and the ODM
created them without constructor arguments. A type that needed a service had
to reach for static state.

The new `TypeRegistry` is set on the `Configuration` of each document manager.
With the bundle, add the `#[AsFieldType]` attribute to your type, and it
becomes a service with its own dependencies:

```php
use Doctrine\Bundle\MongoDBBundle\Attribute\AsFieldType;
use Doctrine\ODM\MongoDB\Types\Type;
use Money\Money;

#[AsFieldType(Money::class)]
final class MoneyType extends Type
{
    public function __construct(private readonly CurrencyConverter $converter)
    {
    }

    // ...
}
```

The type is named after the `Money` class, so the ODM picks it from the type
of the property. The mapping needs no `type` option:

```php
use Doctrine\ODM\MongoDB\Mapping\Attribute as ODM;
use Money\Money;

#[ODM\Document]
class Product
{
    #[ODM\Id]
    public ?string $id = null;

    #[ODM\Field] // The field type is inferred from the "Money" property type
    public Money $price;
}
```

The static methods of `Type`, like
`Type::registerType()`, are deprecated. Read the
[field type cookbook](https://www.doctrine-project.org/projects/doctrine-mongodb-bundle/en/5.7/cookbook/field_type.html)
for all the options.

## More powerful `#[MapDocument]`

*Contributed by [Jérôme Tamarelle](https://github.com/GromNaN) in
[DoctrineMongoDBBundle#1000](https://github.com/doctrine/DoctrineMongoDBBundle/pull/1000),
[#997](https://github.com/doctrine/DoctrineMongoDBBundle/pull/997) and
[#998](https://github.com/doctrine/DoctrineMongoDBBundle/pull/998).*

The `expr` option of `#[MapDocument]` loads a document with an expression. With
Symfony 8.2, the security functions like `current_user()` and `is_granted()`
are now available in these expressions:

```php
use App\Document\Visit;
use Doctrine\Bundle\MongoDBBundle\Attribute\MapDocument;

public function index(
    #[MapDocument(class: Visit::class, expr: 'repository.findLatest(current_user())')]
    iterable $visits,
) {
    // ...
}
```

You can add your own functions with a service tagged
`doctrine_mongodb.odm.document_value_resolver.expression_language_provider`.

With `symfony/doctrine-bridge` 8.2, `expr` also accepts a closure. It receives
the request and the repository, and it is checked by your IDE and by static
analysis:

```php
#[MapDocument(
    class: Product::class,
    expr: static fn (Request $request, DocumentRepository $repository): ?Product => $repository->findOneBy([
        'slug' => $request->attributes->get('slug'),
        'published' => true,
    ]),
)]
Product $product,
```

The expressions are also faster. Parsed expressions are now stored in a cache
pool, and with Symfony 8.2 they are compiled when the cache is warmed up.

## The `Exists` constraint

*Contributed by [Jérôme Tamarelle](https://github.com/GromNaN) in
[DoctrineMongoDBBundle#1002](https://github.com/doctrine/DoctrineMongoDBBundle/pull/1002).*

Symfony 8.2 adds an `EntityExists` constraint, which checks that a value
references an existing entity. The bundle now provides its MongoDB version,
`Exists`:

```php
use App\Document\Product;
use Doctrine\Bundle\MongoDBBundle\Validator\Constraints\Exists;

final class AddToCartRequest
{
    #[Exists(entityClass: Product::class)]
    public string $productId;

    #[Exists(entityClass: Coupon::class, identifierField: 'code')]
    public ?string $couponCode = null;
}
```

By default the value is looked up by identifier. Use `identifierField` to
look it up by another field, or `repositoryMethod` to call your own repository
method. This constraint requires `symfony/doctrine-bridge` 8.2.

## Upgrading

The [UPGRADE-2.18.md](https://github.com/doctrine/mongodb-odm/blob/2.18.x/UPGRADE-2.18.md)
and [UPGRADE-5.7.md](https://github.com/doctrine/DoctrineMongoDBBundle/blob/5.7.x/UPGRADE-5.7.md)
files list the deprecations and behavior changes of these releases.

Thank you to everyone who contributed code and reviews to these releases: [Andreas Braun](https://github.com/alcaeus), [Andrew Ivchenkov](https://github.com/aivchen), [Bilel Barhoumi](https://github.com/bbarhoum1), [Christophe Coevoet](https://github.com/stof), [Claudio Zizza](https://github.com/SenseException), [G Karthik Koundinya](https://github.com/G26karthik), [Grégoire Paris](https://github.com/greg0ire), [Ion Bazan](https://github.com/IonBazan), [Jérôme Tamarelle](https://github.com/GromNaN), [Mohannad Elemary](https://github.com/MohannadElemary), [Oskar Stark](https://github.com/OskarStark), [Pauline Vos](https://github.com/paulinevos) and [Seifeddine Gmati](https://github.com/azjezz).
