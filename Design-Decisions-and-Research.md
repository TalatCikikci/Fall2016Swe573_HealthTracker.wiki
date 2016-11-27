This page contains the research done on certain subjects, key points learned and design decisions made according to them.

## Python vs Java

## Django vs Flask

## Django Authentication Module

## Extending vs Substituting the Django User Model

## Argon2 Password Encryption

**Argon2** is the winner of the [Password Hashing Competition](https://password-hashing.net/) which took place in 2015. Password Hashing Competition was an initiative to establish a standard hashing algorithm that is modern and relevant for all platforms. Django [**recommends**](https://docs.djangoproject.com/en/1.10/topics/auth/passwords/#using-argon2-with-django) the usage of Argon2 as the password hashing algorithm.

Changing the hashing algorithm only requires a line to be added in **PASSWORD_HASHERS** configuration, after the hashing algorithm's library is installed. Django handles the backward compatibility itself. Since it is easy to include and recommended by Django, this hashing system will be used.

**NOTE:** As of Django version 1.10, Argon2 is already in the **PASSWORD_HASHERS** configuration, but it needs to be moved to the first position to be used as the primary hashing algorithm.

**NOTE2:** Do not forget to migrate the new settings into the database. Otherwise the [authentication module will use the older hashing algorithm for authentication](https://github.com/TalatCikikci/Fall2016Swe573_HealthTracker/wiki/Troubleshooting#changing-the-hashing-algorithm).

**Links:**
- [Wikipedia](https://en.wikipedia.org/wiki/Argon2)
- [Specification](https://www.cryptolux.org/images/0/0d/Argon2.pdf)
- [GitHub Repository](https://github.com/p-h-c/phc-winner-argon2)

## List of Useful HTTP Responses

Following is a list of responses that may be used as a quick reference if received during operation.

1xx - Informational
2xx - Success
3xx - Redirection
4xx - Client Error
5xx - Server Error

#### 200 OK
Standard response for successful HTTP requests. The actual response will depend on the request method used. In a GET request, the response will contain an entity corresponding to the requested resource. In a POST request, the response will contain an entity describing or containing the result of the action.

#### 302 Found



**Links:**
- [Wikipedia](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)