As the name implies, these classes are intended to allow or not allow access to the query constructor. In this way the developer can implement his own logic of roles, permissions and even add validations of the data received in the body of the request.

Authorizers are a mandatory requirement for each resource in your schema. These objects extend from the `Restql\Authorizer` class which implements the `Restql\Contracts\AuthorizerContract` interface.

```php
<?php

namespace Restql\Contracts;

interface AuthorizerContract
{
    /**
     * Can get one or more resources.
     *
     * @param  array $clausules
     * @return bool
     */
    public static function get(array $clausules = []): bool;

    /**
     * Can create one or more resources.
     *
     * @param  array $clausules
     * @return bool
     */
    public static function post(array $clausules = []): bool;

    /**
     * Can update one or more resources.
     *
     * @param  array $clausules
     * @return bool
     */
    public static function put(array $clausules = []): bool;

    /**
     * Can update one or more resources.
     *
     * @param  array $clausules
     * @return bool
     */
    public static function patch(array $clausules = []): bool;

    /**
     * Can delete one or more resources.
     *
     * @param  array $clausules
     * @return bool
     */
    public static function delete(array $clausules = []): bool;
}
```

As you can see the methods in this contract have the same name as the commonly used HTTP verbs. In this way RestQL knows which method to execute based on the HTTP method of the request.

## **Creating authorizers**

You can create and declare authorizers for each value in your schema by running the following command.

```bash
php artisan restql:authorizer BookAuthorizer
```

This will create a new authorizer in the namespace `App\Restql\Authorizers\BookAuthorizer` with the following source code.

```php
<?php

namespace App\Restql\Authorizers;

use Restql\Authorizer;

final class BookAuthorizer extends Authorizer
{
  // ...
}
```

Once finished, you could define methods based on the HTTP verbs enabled for your `App\Book` model.

```php
<?php

namespace App\Restql\Authorizers;

use Restql\Authorizer;

final class BookAuthorizer extends Authorizer
{
  // ...
  
  public static function get(array $clausules = []): bool
  {
    return true;
  }

  // ...
}
```

In this way, clients can only access the `books` resource using the GET method.

## **Permissive authorizers**

If you don't want to define an authorizer for each resource in your schema, you could create a permissive authorizer that uses multiple resources.

```bash
php artisan restql:authorizer PermissiveAuthorizer
```

Then have all of its approver methods return true.

```php
<?php

namespace App\Restql\Authorizers;

use Restql\Authorizer;

final class PermissiveAuthorizer extends Authorizer
{
  // ...
  
  public static function get(array $clausules = []): bool
  {
    return true;
  }

  public static function post(array $clausules = []): bool
  {
    return true;
  }

  // ...
}
```

Finally use this permissive authorizer on each of your declared resources.

```php
<?php
// config/restql.php

return [
  // ...
  'schema' => [
    'books' => [
      'class' => 'App\Book',
      'authorizer' => 'App\Restql\Authorizers\PermissiveAuthorizer',
      'middlewares' => []
    ]
  ]
];
```