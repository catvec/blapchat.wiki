# Table Of Contents
- [Errors](#errors)
- [Structure](#structure)
- [Errors And The API](#errors-and-the-api)
- [Error Interface](#error-interface)

# Errors
The BlapChat platform declares a common error format. This error format is meant
to be useful and informative.

Each error will provide the same basic information:

- Who encountered it
- What action was taking place
- What data was provided with the action
- HTTP code which represents error
- Technical reason
- User friendly reason
- What technical support can do about it
- What the user can do about it

# Structure
To present error information the following data schema will be used:

- who (Integer): Id of user who encountered the error
- target ([[Event Target|Events#target]]): Event target that invoked process
                                           which errored.
- data (Interface{}): Any event data provided when process was invoked
- http_code (Integer): HTTP code which represents error
- technical_reason (String): Technical message describing error cause
- user_reason (String): User friendly message describing error cause
- technical_fix (String): Technical message describing what can be done to fix
                          the error
- user_fix (String): User friendly message describing what can be done to fix
                     the error

# Errors And The API
The BlapChat API is the system which all clients will interact with. If an issue
occurs while serving an API response, the BlapChat API will return one or more
errors in the format described above.

Every API response includes an `errors` field. This field contains an array of
errors in the format described above.

One can determine if their API request was a success by checking the number of
elements in the `errors` field. If there are 0 elements in the `errors` field,
the request was a success.

# Error Interface
In the Golang server code errors are represented via a custom Error interface.
With the following methods:

- `Who() string`
- `Target() Target`
- `Data() interface{}`
- `HTTPCode() int`
- `TechReason() string`
- `UserReason() string`
- `TechnicalFix() string`
- `UserFix() string`
