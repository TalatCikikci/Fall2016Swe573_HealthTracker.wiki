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
This is an example of industry practice contradicting the standard. The HTTP/1.0 specification (RFC 1945) required the client to perform a temporary redirect (the original describing phrase was "Moved Temporarily"), but popular browsers implemented 302 with the functionality of a 303 See Other. Therefore, HTTP/1.1 added status codes 303 and 307 to distinguish between the two behaviours. However, some Web applications and frameworks use the 302 status code as if it were the 303.

#### 303 See Other
The response to the request can be found under another URI using a GET method. When received in response to a POST (or PUT/DELETE), the client should presume that the server has received the data and should issue a redirect with a separate GET message.

#### 307 Temporary Redirect
In this case, the request should be repeated with another URI; however, future requests should still use the original URI. In contrast to how 302 was historically implemented, the request method is not allowed to be changed when reissuing the original request. For example, a POST request should be repeated using another POST request.

#### 403 Forbidden
The request was a valid request, but the server is refusing to respond to it. The user might be logged in but does not have the necessary permissions for the resource.

#### 404 Not Found
The requested resource could not be found but may be available in the future. Subsequent requests by the client are permissible.

#### 408 Request Time-out
The server timed out waiting for the request. According to HTTP specifications: "The client did not produce a request within the time that the server was prepared to wait. The client MAY repeat the request without modifications at any later time."

#### 500 Internal Server Error
A generic error message, given when an unexpected condition was encountered and no more specific message is suitable.

#### 503 Service Unavailable
The server is currently unavailable (because it is overloaded or down for maintenance). Generally, this is a temporary state.

**Links:**
- [Wikipedia](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)

## Usage of "Requests" Library for Python

"Requests" is a community-made library that allows an easy implementation for applications that use HTTP/1.1 requests to provide or consume RESTful APIs.

- [Homepage](http://docs.python-requests.org/en/master/)
- [Wikipedia](https://en.wikipedia.org/wiki/Requests_(software))
- [GitHub Repository](https://github.com/kennethreitz/requests)

## Creating Custom Signals

"Signals" are an important and very helpful module of Django framework. They allow for certain actions to be triggered at certain events in the system. Django has some built-in signals such as "pre-save" and "post-save" which perform tasks before and after a data is saved at the databaase respectively. Yet the built-in signals are not sufficient for Fitster application. Hence; some new signals have been implemented.

The implemented signals reside in the "signals.py" file.
```
# user_initiated signal will be used to inform the system of a new user being
# saved to the datbase
user_initiated = django.dispatch.Signal(
                providing_args=["instance", 
                                "dateofbirth", 
                                "gender", 
                                "height", 
                                "weight", 
                                "notes"])

# item_added signal will inform the system of a new item being saved by the 
# user.
item_added = django.dispatch.Signal(
                providing_args=["itemno", 
                                "itemname", 
                                "itemquantity", 
                                "itemunit", 
                                "itemdate", 
                                "userid"])
```
  
The "user_initiated" signal fires off after a user has been created in the database, so that a user already exists when additional information with One-to-One relation to that user is being inserted. Otherwise system cannot relate the inserted information to a user and raises an exception. Built-in "user_created" signal caused the aforementioned exception.
  
The "item_added" signal fires off whenever a user declares that a food has been consumed or an activity has been done. This signal allows the insertion of required information to the database after the declarations.