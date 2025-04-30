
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

## HTML Forms Overview

Web forms (`<form>`) allow users to submit data to a server. The form defines:
- **action**: URL where the data is sent,
- **method**: HTTP method used, typically `GET` or `POST`.

Example:
```html
<form action="submit.php" method="get">
  <!-- Input fields -->
</form>
```

---

## Example: GET Form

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

### Example GET Request Sent
```
GET /welcome_get.php?name=Adam&email=adam@example.com HTTP/1.1
Host: example.com
```

---

## Example: PHP Script (welcome_get.php)

```php
<html>
  <body>
    Welcome <?php echo $_GET["name"]; ?><br>
    Your email address is: <?php echo $_GET["email"]; ?>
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
