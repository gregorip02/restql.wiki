Resolvers are developer customizable classes that allow you to return specific data types for your application. RestQL includes a resolver called `WhoamiResolver` which, as its name implies, returns the data of the authenticated user in your application.

Resolvers can be declared in the `resolvers` key of your configuration.

```php
<?php
// config/restql.php

return [
  // ...
  'resolvers' => [
    'whoami' => [
      'class' => 'Restql\Resolvers\WhoamiResolver',
      'authorizer' => 'Restql\Authorizers\WhoamiAuthorizer',
      'middlewares' => ['auth']
    ],

    // More custom resolvers...
  ]

  // ...
];
```

Let's see how this works internally.

```php
<?php

namespace Restql\Resolvers;

// ...

final class WhoamiResolver extends Resolver implements SchemaHandlerContract
{
    /**
     * Implement the model|resolver handler.
     *
     * @param  \Restql\SchemaDefinition $schema
     * @return \Illuminate\Support\Collection
     */
    public function handle(SchemaDefinition $schema): Collection
    {
        $user = Auth::user();

        return Collection::make($user);
    }
}
```

As you can see, the resolvers have to implement the handle method and by contract, it has to return a collection with the customized data, in this case the authenticated user.

## **Creating resolvers**

You can create your own solve using.

```bash
php artisan restql:resolver MyCustomResolver
```

Similar to defining resources in the schema, you must create an authorizer for your resolver.

```php
php artisan restql:authorizer MyCustomResolverAuthorizer
```

Then record this in your configuration file.
```php
<?php
// config/restql.php

return [
  // ...
  'resolvers' => [
    'custom' => [
      'class' => 'Restql\Resolvers\MyCustomResolver',
      'authorizer' => 'Restql\Authorizers\MyCustomResolverAuthorizer',
      'middlewares' => []
    ],

    // More custom resolvers...
  ]

  // ...
];
```

Finally implement your logic in the created file.

```php
<?php

// ...

final class MyCustomResolver extends Resolver implements SchemaHandlerContract
{
    /**
     * Implement the resolver handler.
     *
     * @param  \Restql\SchemaDefinition $schema
     * @return \Illuminate\Support\Collection
     */
    public function handle(SchemaDefinition $schema): Collection
    {
        return Collection::make([]);
    }
}
```