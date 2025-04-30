
## HTTP Message Structure

HTTP messages consist of the following components:

### Request Message
- **Start Line**: Contains the HTTP method (e.g., GET, POST).
- **Headers**: Key-value pairs that provide metadata.
- **Body**: Used mainly with POST to send data.

### Response Message
- **Status Line**: Provides the status code (e.g., 200 OK).
- **Headers**: Metadata from the server.
- **Body**: Usually contains the HTML or other response content.

---

## HTTP Message Privacy

>  HTTP is not encrypted.

Anyone able to access a network packet can:
- Read all headers (request and response),
- See HTML content,
- Intercept form data (e.g., login info, messages).

 Use **HTTPS** to protect HTTP traffic.

---

## Forms in HTML

A form (`<form>`) on a webpage allows a user to enter data to:
- Be **processed client-side** (e.g., with JavaScript), or
- Be **submitted server-side** (e.g., PHP scripts via GET or POST).

Basic structure:
```html
<form action="endpoint.php" method="get|post">
  <input type="text" name="example">
</form>
```

- `action` specifies the server-side script URL.
- `method` determines how the data is sent (`get` or `post`).

---

## Example: HTML Form using GET

```html
<html>
  <head>
    <title>NET 225 GET Sample Form</title>
  </head>
  <body>
    Hello NET 225 Student - Please provide the following for this simple GET form:<br>
    <form action="welcome_get.php" method="get">
      Name: <input type="text" name="name"><br>
      E-mail: <input type="text" name="email"><br>
      <input type="submit">
    </form>
  </body>
</html>
```

### Resulting GET Request:

```
GET /welcome_get.php?name=adam&email=ag@test.com HTTP/1.1
Host: demo-site.com
```

---

## Example: PHP Script Handling GET (`welcome_get.php`)

```php
<html>
  <body>
    Welcome <?php echo $_GET["name"]; ?><br>
    Your email address is: <?php echo $_GET["email"]; ?>
  </body>
</html>
```

---

## Example: HTML Form using POST

```html
<html>
  <head>
    <title>NET 225 POST Sample Form</title>
  </head>
  <body>
    Hello NET 225 Student - Please provide the following for this simple POST form:<br>
    <form action="welcome_post.php" method="post">
      Name: <input type="text" name="name"><br>
      E-mail: <input type="text" name="email"><br>
      <input type="submit">
    </form>
  </body>
</html>
```

### Resulting POST Request (Simplified):

```
POST /welcome_post.php HTTP/1.1
Host: demo-site.com
Content-Type: application/x-www-form-urlencoded
Content-Length: 42

name=adam&email=ag@test.com
```

---

## Example: PHP Script Handling POST (`welcome_post.php`)

```php
<html>
  <body>
    Welcome <?php echo $_POST["name"]; ?><br>
    Your email address is: <?php echo $_POST["email"]; ?>
  </body>
</html>
```

---

## GET vs POST Comparison

| Feature                       | GET                            | POST                           |
|------------------------------|--------------------------------|--------------------------------|
| Data visible in URL          | Yes                         | No                          |
| Can be cached                | Yes                         | No                          |
| Stored in browser history    | Yes                         | No                          |
| Bookmarkable                 | Yes                         | No                          |
| Length limitations           | Yes                         | No                          |
| Suitable for sensitive data  | No                          | Yes                         |

>  Avoid using GET to send passwords or sensitive data.

---

## Summary

- **GET**: Use for non-sensitive, idempotent requests (e.g., search).
- **POST**: Use for sensitive or large payloads, especially when modifying data.
- Prefer **HTTPS** for all communications involving personal data.

---

## Resources

- [MDN – HTTP Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)
- [W3Schools – HTML Forms](https://www.w3schools.com/html/html_forms.asp)
- [PHP Manual – Superglobals](https://www.php.net/manual/en/language.variables.superglobals.php)
