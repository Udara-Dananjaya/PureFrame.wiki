
# PureFrame PHP Framework Documentation

PureFrame is a lightweight, object-oriented framework designed to simplify web application development. It follows the Model-View-Controller (MVC) architecture, separating application logic from presentation. This documentation provides an overview of the framework's features, components, and usage guidelines.

## Table of Contents

1. [Introduction](#introduction)
2. [Installation](#installation)
3. [Configuration](#configuration)
4. [Routing](#routing)
5. [Controllers](#controllers)
6. [Models](#models)
7. [Views](#views)
8. [Database Integration](#database-integration)
9. [Error Handling](#error-handling)
10. [Helpers](#helpers)
11. [Security](#security)
12. [Testing](#testing)
13. [Deployment](#deployment)

## 1. Introduction <a name="introduction"></a>

PureFrame is a PHP framework that aims to provide a streamlined development experience for web applications. It offers a set of tools and libraries to help developers build efficient and maintainable code. Key features of PureFrame include:

- Lightweight and efficient architecture
- Model-View-Controller (MVC) design pattern
- Easy routing and URL handling
- Database integration
- Error handling and debugging support
- Security features
- Testing capabilities
- Simplified deployment process

## 2. Installation <a name="installation"></a>

To install PureFrame, follow these steps:

1. Download the PureFrame framework package from the official website or repository.
2. Extract the package to your desired location on the web server.
3. Configure your web server to point to the public directory of the framework (e.g., `public/`) as the document root.
4. Update the framework's configuration file (`config.php`) with the necessary settings for your application.
5. Start building your application using PureFrame!

## 3. Configuration <a name="configuration"></a>

The configuration of PureFrame is done through the `config.php` file. This file contains various settings and parameters that define the behavior of the framework and your application. Some key configuration options include:

- Debug mode: Enable or disable debug mode for development and debugging purposes.
- Base URL: Set the base URL of your application.
- Database settings: Configure the database connection details.
- SMTP settings: Set up SMTP server details for sending emails.
- Default controller and method: Specify the default controller and method to be executed when no specific route is matched.

## 4. Routing <a name="routing"></a>

PureFrame provides a powerful routing system that allows you to define custom URL patterns and map them to specific controller methods. Routing is defined in the `routes.php` file. You can define routes using HTTP verbs (GET, POST, etc.) and specify the corresponding controller and method to handle the request.

Example route definition:

```php
$router->get('/', 'HomeController@index');
$router->post('/users', 'UserController@store');
```

In the above example, a GET request to the root URL will be handled by the `index` method of the `HomeController`. A POST request to the `/users` URL will be handled by the `store` method of the `UserController`.

## 5. Controllers <a name="controllers"></a>

Controllers in PureFrame are responsible for handling incoming requests, processing data, and returning responses. Controllers should be placed in the `controllers/` directory. A controller class should extend the base `Controller` class provided by PureFrame.

Example controller:

```php
class HomeController extends Controller
{
    public function index()
    {
        // Process the request and prepare

 data
        $data = [
            'title' => 'Welcome to PureFrame',
            'message' => 'Hello, world!'
        ];

        // Render a view with the prepared data
        return $this->view('home', $data);
    }
}
```

In the above example, the `index` method of the `HomeController` prepares data and renders a view named `home`. The rendered view is returned as the response to the request.

## 6. Models <a name="models"></a>

Models in PureFrame represent the data and business logic of your application. They interact with the database and provide an interface to perform CRUD (Create, Read, Update, Delete) operations. Models should be placed in the `models/` directory and can make use of the `Model` trait provided by PureFrame.

Example model:

```php
class User extends Model
{
    protected $table = 'users';
    protected $fillable = ['name', 'email', 'password'];
}
```

In the above example, the `User` model extends the base `Model` class and defines the database table name and fillable columns. This allows you to easily perform database operations such as selecting, inserting, updating, and deleting records.

## 7. Views <a name="views"></a>

Views in PureFrame are responsible for rendering the HTML and presenting the data to the user. Views should be placed in the `views/` directory and can use a templating engine if enabled in the configuration. Views can be rendered using the `view` method provided by the base `Controller` class.

Example view:

```html
<!-- views/home.php -->
<html>
<head>
    <title><?= $title ?></title>
</head>
<body>
    <h1><?= $message ?></h1>
</body>
</html>
```

In the above example, the `home` view displays the title and message data passed from the controller.

## 8. Database Integration <a name="database-integration"></a>

PureFrame provides seamless integration with databases using the built-in `Database` class and the `Model` trait. The database connection details are defined in the configuration file. You can execute raw queries or use the query builder methods provided by the `Database` class to perform database operations.

Example query using the query builder:

```php
$users = $this->query('SELECT * FROM users WHERE role = :role', ['role' => 'admin']);
```

In the above example, a query is executed to select all users with the role "admin". The query builder automatically handles parameter binding to prevent SQL injection vulnerabilities.

## 9. Error Handling <a name="error-handling"></a>

PureFrame provides built-in error handling and debugging support. When debug mode is enabled, detailed error messages and stack traces are displayed for easy debugging during development. In production mode, error messages are logged to a file or sent via email to the administrator.

To handle custom error pages, you can create error views in the `views/errors/` directory. PureFrame automatically redirects to the appropriate error view based on the HTTP status code.

## 10. Helpers <a name="helpers"></a>

PureFrame includes various helper functions and libraries to assist in common tasks such as input validation, form handling, session management, encryption, and more. Helpers are located in the `helpers/` directory and can be loaded and used as needed.

Example usage of a helper function:

```php
$email = input('email'); // Retrieve a value from the input data
$hashedPassword = encrypt('password123'); // Encrypt a password
```

In the above example, the `input` helper function is used to retrieve the value of the `email` field from the

 input data. The `encrypt` helper function is used to hash a password.

## 11. Security <a name="security"></a>

PureFrame includes several security features to help protect your application from common security vulnerabilities. These include input validation, CSRF (Cross-Site Request Forgery) protection, secure session handling, and secure password hashing.

Ensure that you follow security best practices and sanitize user input to prevent SQL injection, XSS (Cross-Site Scripting), and other vulnerabilities.

## 12. Testing <a name="testing"></a>

PureFrame provides testing capabilities through the use of testing frameworks such as PHPUnit. You can create test classes in the `tests/` directory and write test methods to verify the functionality of your application.

Example test case:

```php
class UserControllerTest extends TestCase
{
    public function testStoreUser()
    {
        // Simulate a request to store a user
        $response = $this->post('/users', ['name' => 'John Doe', 'email' => 'johndoe@example.com']);

        // Assert that the user was successfully stored
        $this->assertDatabaseHas('users', ['name' => 'John Doe', 'email' => 'johndoe@example.com']);
        $this->assertResponseOk();
    }
}
```

In the above example, a test case is written to simulate a request to store a user. Assertions are made to verify that the user was successfully stored in the database and that the response status is OK.

## 13. Deployment <a name="deployment"></a>

When deploying a PureFrame application to a production environment, ensure that you:

- Set the debug mode to `false` in the configuration file.
- Configure the web server to point to the public directory as the document root.
- Set appropriate file permissions for security.
- Use a secure database connection and update the database configuration.
- Remove unnecessary files and directories from the production environment for security.

Following these guidelines will help ensure a secure and optimized deployment of your PureFrame application.

## Conclusion

This documentation provides an overview of the PureFrame PHP Framework and its key features. By following the guidelines and using the provided components, you can build efficient and maintainable web applications. For detailed usage instructions and additional features, refer to the