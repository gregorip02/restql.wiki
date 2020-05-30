Clauses are the actions that the RestQL query builder is allowed to apply to your model. Initially this package has defined a series of clauses that you can use, modify or eliminate directly in the configuration. Generally a clause could look like the following code.

```php
<?php

namespace Restql\Clausules;

use Restql\Clausule;
use Illuminate\Database\Eloquent\Builder as QueryBuilder;

class TakeClausule extends Clausule
{
    /**
     * The allowed verbs for a determinated clausule.
     *
     * @var array
     */
    protected $allowedVerbs = ['all'];

    /**
     * Implement the clausule query builder.
     *
     * @param \Illuminate\Database\Eloquent\Builder $builder
     * @return void
     */
    public function build(QueryBuilder $builder): void
    {
        $builder->take($this->arguments->first(null, 15));
    }

    /**
     * Throw a exception if can't build this clausule.
     *
     * @return void
     */
    protected function canBuild(): void
    {
        parent::throwIfMethodIsNotAllowed('take');
    }
}
```

As you can imagine, this code applies the "take" clause to the query constructor with the value received in the body of the request.

As mentioned above, clauses are declaraded in your configuration file as an associative array where the key represents the way that clients access it and the value is a string with the clause's namespace. So to enable this clause, it must be registered in your scheme as follows.

```php
<?php

// config/restql.php

return [
  // ...
  'clausules' => [
    // More clausules ...
    'take' => 'Restql\Clausules\TakeClausule'
  ]
  // ...
];
```

All clauses are executed in the same order that the client sends them. Thus, if a client sends a query like the following.

```javascript
{
  "books": {
    "take": 10,
    "select": "subtitle"
  }
}
```

RestQL will interpret this as the following code.

```php
<?php

$query->take(10)->select(['subtitle']);
```
In this case, you should not have problems if you send the data you want to receive first and then the amount of it.

## **Access**

In certain clauses, access using specific HTTP methods is prohibited. for example, if you want to create resources you could not do it by sending your query using GET, instead, you should do it using POST. To define this, use the `$allowedVerbs` property as noted in the following code.

```php
<?php

// ...

class MyClausule extends Clausule 
{
    /**
     * The allowed verbs for a determinated clausule.
     *
     * @var array
     */
    protected $allowedVerbs = ['get', 'post'];
    
    // ...
}
```

Let's look at an example of resource creation in the next title.

## **Mutations**

Within the ecosystem, there are other types of clauses that mutate the data of its application. For example, if you want to create multiple resources of different types you could do it using a simple query. 

Imagine that you have a requirement in your application to create tasks, in your frontend, a javascript developer makes a nice form that allows you to create new fields to add more tasks. At the end, there is a button to save the changes. Using RestQL, you could make a request using the POST method with the following body.

```javascript
{
  "taks": {
    "create": [
      { "author_id": 100, "do": "Run in the morning" },
      { "author_id": 100, "do": "Study javascript"   },
      { "author_id": 100, "do": "Code review" }
    ]
  }
}
```

RestQL will fill a collection of models with the submitted data. Then it will save them in its database and continue with its life cycle, that is, you can send a selection clause like the following.


```javascript
{
  "taks": {
    "create": [
      // ...
    ],
    "select": ["completed", "do", "created_at"]
  }
}
```

Finally, not only will you be able to create many records in a single request, but you can also know in advance the data that your backend will return from the client.

# **Clauses available**

## **Select**

Filter the data by the client needs only.

##### Json Format
```javascript
{
    // List of attributes
    "select": ["name", "email", "age"],

    // String as attribute, for only one field
    "select": "name"
}
```

> This clausule add the model primaryKey name using the getKeyName() method.
> In this example, we used the "id" as primary key.

##### RestQL Implementation
```php
<?php
// List of attributes
$query->select(["id", "name", "email", "age"]);

// String as attribute, for only one field
$query->select(["id", "name"]);
```

## **Take**

Set the "limit" value of the query.

##### Json Format
```javascript
{
    "take": 10
}
```

##### RestQL Implementation
```php
<?php
$query->take(10);
```

> **Important** The limit and take query builder methods may not be used when constraining eager loads.

## **Where**

Add a basic where clause to the query.

##### Json Format
```javascript
{
    // Using explicit attributes
    "where": {
        "column": "id", // Optional, default is "id"
        "operator": "=", // Optional, default is "="
        "value": 100
    },

    // Using implicit attributes
    "where": ["id", 100],

    // Using super implicit attributes, this filter by the primary key
    "where": 100
}
```

##### RestQL Implementation
```php
<?php
// Using explicit attributes
$query->where("id", "=", 100);

// Using implicit attributes
$query->where("id", 100);

// Using super implicit attributes, this filter by the primary key
$query->where($model->getKeyName(), 100);
```

## **Sort**

Sort the data by the column name.

##### Json Format
```javascript
{
    // Using explicit attributes
    "sort": {
        "column": "name",
        "direction": "desc" // Optional, default is "asc"
    },

    // Using implicit attributes
    "sort": ["name", "desc"],

    // Using super implicit attributes
    "sort": "name"
}
```

##### RestQL Implementation
```php
<?php
// Using explicit attributes
$query->orderBy("name", "desc");

// Using implicit attributes
$query->orderBy("name", "desc");

// Using super implicit attributes
$query->orderBy("name");
```

## **With**

The with clausule allow you to include model relationships. For example, if an model
called `Book` has a relationship called `Author`, you will can get these data in
one request.


##### Json Format
```javascript
{
    "books": {
        // Add yor clausules, then add more data.
        "select": "title",
        "with": {
            // The with objet wanna be a relationship list with more
            // RestQL Clausules.
            "author": {
                "select": "name",
                // In effect, here you will can add more "with" clausules..
                "with": {
                    // Author relathionships...
                }
            }
        }
    }
}
```

##### RestQL Implementation
```php
<?php
$query->select(['title'])->with([
    'author' => static function (Relation $relation) {
        $relation->select(['name']);
        $relation->with(/* More author relation here */);
    }
])
```
