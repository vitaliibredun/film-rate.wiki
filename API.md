<b> /!\ work in progress. </b>

This page describes the API for the Film rating social media.

# General Information

This API is based on the ideas of the RESTful API.

# Projects

## List of projects

**GET** `/projects.json`

Returns the list of projects.

Response: Status code: 200

``` json
[{
    "id": 53,
    "name": "Name of the project",
    "short_description": "Short description",
    "created": "2014-10-06 13:06:05.130285Z",
    "author_id": 2159
}, {
    ...
}]
```

Notes:

 - Private projects will not appear in this list.
 - The result is paginated (100 items per page)

## Details for a project

**GET** `/project/{project_id}.json`

Return the properties for a project for the given project_id.

Response: Status code: 200

```json
{
    "geometry": {
        "type": "MultiPolygon",
        "coordinates": [
            [
                [
                    [[[[-10.716800237592842, 6.249249636476994], [-10.716388083559112, 6.251156960592158], [...], [-10.716800237592842, 6.249249636476994]]]]
                ]
            ]
        ]
    },
    "type": "Feature",
    "id": 53,
    "properties": {
        "name": "The project name",
        "description": "The description"
    }
}
```

# Tasks

## List of tasks with state and lock status

**GET** `/project/{project_id}/tasks.json`

Returns the list of tasks for a project.

Response: Status code 200

``` json
{
    "type": "FeatureCollection",
    "features": [{
        "geometry": {
            "type": "MultiPolygon",
            "coordinates": [
                [
                    [
                        [-1.4639282223940357, 12.35878304481958],
                        [-1.4611816403632567, 12.35878304481958],
                        [-1.4611816403632567, 12.361465965167433],
                        [-1.4639282223940357, 12.361465965167433],
                        [-1.4639282223940357, 12.35878304481958]
                    ]
                ]
            ]
        },
        "type": "Feature",
        "id": 53,
        "properties": {
            "y": 70071,
            "x": 65003,
            "state": 0,
            "locked": null,
            "zoom": 17
        }
    }, {
        [...]
    }]
}
```

Notes:
 
 - x, y and zoom: the position of the task is in a mercator grid. May not be available if the task is an arbitrary polygon.
 - state: the current state of the task.
  - 0: ready, not worked on yet,
  - 1: invalidated,
  - 2: done,
  - 3: validated,
  - -1: removed.
 - locked: tells whether the task is currently locked or not.

## Task details (not implemented yet)

**GET** `/project/{project_id}/task/{task_id}.json`

Returns the details informations about a task.

Response: Status code 200

```json
{
    "geometry": {
        "type": "MultiPolygon",
        "coordinates": [
            [
                [
                    [-1.4639282223940357, 12.35878304481958],
                    [-1.4611816403632567, 12.35878304481958],
                    [-1.4611816403632567, 12.361465965167433],
                    [-1.4639282223940357, 12.361465965167433],
                    [-1.4639282223940357, 12.35878304481958]
                ]
            ]
        ]
    },
    "type": "Feature",
    "id": 53,
    "properties": {
        "y": 70071,
        "x": 65003,
        "state": 0,
        "locked": null,
        "zoom": 17
    }
}
```

## Validate (not implemented yet)

**PUT** `/project/{project_id}/task/{task_id}/state`

Request body:

```json
{
    "state": 3,
    "comment": "A comment"
}
```

Response:

```json
{
    "msg": "Task validated"
}
```

Note:

The task MUST be locked.

The comment is optional.

## Invalidate (not implemented yet)

**PUT** `/project/{project_id}/task/{task_id}/state`

Request body:

```json
{
    "state": 1,
    "comment": "A comment"
}
```

Response: Status code 200

```json
{
    "msg": "Task invalidated"
}
```

Note:

The task MUST be locked.

The comment is **mandatory**.

## Lock (not implemented yet)

**POST** `/project/{project_id}/task/{task_id}/lock`

Locks the given task. Required prior to mark as done or validate. Other contributors will not be able to change the task state if task is locked.

A task may be automatically unlocked after a given amount of time (2 hours).

Response: Status code 200

```json
{
    "msg": "Task locked"
}
```

## Unlock (not implemented yet)

**DELETE** `/project/{project_id}/task/{task_id}/lock`

Unlocks the given task.

Response: Status code 200

```json
{
    "msg": "Task unlocked"
}
```

## Create a task (XYZ) (not implemented yet)

**POST** `/project/{project_id}/task`

Creates a new task in the given project for a position in the mercator grid.

Request body:

```json
{
    "x": 152,
    "y": 524,
    "z": 9
}
```
 - x, y, z: The position (column, row, and zoom) in the web mercator grid. Only valid if the project is in a "grid mode".

Response: Status code 200

```json
{
    "msg": "Task created",
    "task": {
        "id": 24
    }
}
```

Note:

A task can also be created using a geometry. See below.

## Create a task (Geometry) (not implemented yet)

**POST** `/project/{project_id}/task`

Creates a new task in the given project using a GeoJSON geometry.

Request body:

```json
{
    "type": "MultiPolygon",
    "coordinates": [
        [
           [
                [[[[-10.716800237592842, 6.249249636476994], [-10.716388083559112, 6.251156960592158], [...], [-10.716800237592842, 6.249249636476994]]]]
            ]
        ]
    ]
}
```

Response: Status code 200

```json
{
    "msg": "Task created",
    "task": {
        "id": 24
    }
}
```

Note:

The geometry must be a polygon or multipolygon.

A task can also be created using a position in the mercator grid. See above.












# API Document for Rate Assistant
This is the REST API document for Rate Assistant, a currency exchange rate search and subscription application.

### 1. Currency

(1)`api/currencies`

   - Get currency list.
   - method: GET
   - param:
      - lan(String): language of this device
      - rev(int): currency revision
   - return:
      - currencies(Array\<Currency): currency list
      - revision(int): current revision

(2)`api/currencies/add`

   - Get currency list.
   - method: POST
   - param:
      - code(String): currency code
   - return:
      - result: currency message

### 2. Rate

(1)`api/rate/current`

   - Get current exchange rate.
   - method: GET
   - header:
      - token(String): authentication token, needed only favorite is true
   - param:
      - from(String): physical id of from currency
      - to(String): physical id of to currency
      - favorite(boolean): load only favorite currencies' exchange rate or not
   - return if from and to are not null at same time
      - rate(double): current exchange rate
   - return if from or to is not null
      - rates(Dictionary<String, double>): dictionary of currency physical id and current exchange rate. Authentication token is necessary when favorite is true.
   - ErrorCodeTokenError(350): Authentication token error.

(2)`api/rate/history`

   - Get historical exchange rate.
   - method: GET
   - param:
      - from(String): physical id of from currency
      - to(String): physical id of to currency
      - start(long): start timestamp
      - end(long): end timestamp
   - return 
      - data(ChartData): historical exchange rate

### 3. User

(1)`api/user/register`

   - Register a new account.
   - method: POST
   - param:
      - email(String): email of an account
      - password(String): password of this account
      - telephone(String): telephone of this account
      - uname(String): user name
   - return:
      - uid(String): physical id of this account.
   - error:
      - ErrorCodeEmailExsit(300): This email has been signed up.
      - ErrorCodeTelephoneExsit(200): This telephone has been signed up.

(2)`api/user/login`

   - Login at first time.
   - method: POST
   - param:
      - email(String): email of an account
      - password(String): password of this account
      - device_token(String): device token from APNs server
      - os(String): name of operating system and system version
      - did(String): uuid of device
      - lan(String): main language of this device
   - return:
      - login_token(String): token for this device
   - error:
      - ErrorCodePasswordWrong(301): Password is wrong.
      - ErrorCodeAccountNotFound(302): This account is not exist.

(3)`api/user/logout`

   - Logout an account.
   - method: DELETE
   - header:
      - token(String): authentication token
   - return:
      - status(String): logout status
   - error:
      - ErrorCodeTokenError(350): Authentication token error.

(4)`api/user/change_uname`

   - Modify user name.
   - method: POST
   - header:
      - token(String): authentication token
   - param:
      - uname(String): new user name
   - error:
      - ErrorCodeTokenError(350): Authentication token error.

(5)`api/user/device_token`

   - Resubmit device token when app is opened.
   - method: POST
   - header:
      - token(String): authentication token
   - param:
      - device_token(String): the new device token from APNs server.
      - lan(String): main language of this device
   - return:
      - token(String): new authentication token
      - uname(String): name of this user
      - telephone(int): telephone of this user
      - email(String): email of this user
   - error:
      - ErrorCodeTokenError(350): Authentication token error.

(6)`api/user/favorite`

   - Add or remove a favorite currency.
   - method: POST
   - header:
      - token(String): authentication token
   - param:
      - cid(String): currency id
      - favorite(boolean): add(use true) or remove(user false) this favorite currency
   - return:
      - fid(String): physical id of this favorite reocrd
   - error:
      - ErrorCodeTokenError(350): Authentication token error.

(7)`api/user/subscribe`

   - Add a new subscription.
   - method: POST
   - header:
      - token(String): authentication token
   - param:
      - sname(String): Subscription name
      - from(String): Physical id of from currency
      - to(String): Physical id of to currency
      - isEnable(boolean): This subscription is enable or not
      - isSendEmail(boolean): Send email to user
      - isSendSms(boolean): Send SMS to user
      - threshold(double): threshold
      - isAbove(boolean): Notify user when current rate value is above than threshold or not.
   - return:
      - sid(String): physical id of this subscription
   - error:
      - ErrorCodeTokenError(350): Authentication token error.
      - ErrorCodeMailNeedActivate(330): Email not active.

(8)`api/user/subscribe`

   - Delete a subscription.
   - method: DELETE
   - header:
      - token(String): authentication token
   - param:
      - sid(String): physical id of this subscription
   - return:
      - isDeleted(boolean): this subscription is deleted successfully or not
   - error:
      - ErrorCodeTokenError(350): Authentication token error.

(9)`api/user/subscribe/update`

   - Update subscription content.
   - method: POST
   - header:
      - token(String): authentication token
   - param:
      - sid(String): physical id of this subscription
      - sname(String): Subscription name
      - isEnable(boolean): This subscription is enable or not
      - isSendEmail(boolean): Send email to user
      - isSendSms(boolean): Send SMS to user
      - threshold(double): threshold
      - isAbove(boolean): Notify user when current rate value is above than threshold or not.
   - return:
      - sid(String): physical id of this subscription
   - error:
      - ErrorCodeTokenError(350): Authentication token error.
      - ErrorCodeMailNeedActivate(330): Email not active.

(10)`api/user/subscribes`

   - Update subscription list.
   - method: PUT
   - header:
      - token(String): authentication token
   - param:
      - rev(int): revision id
      - sids(Array\<String>): physical id list of subscriptions
   - return:
      - isUpdated(boolean): subscriptions are updated or not
      - data.createdOrUpdated(Array\<Subscribe>): new subscriptions or updated subscriptions.
      - data.deletedSubcribes(Array\<String>): physical id list of deleted subscriptions
      - data.rates(Dictionary\<String, double>): current rates for subscriptions
      - current(int): current revision
   - error:
      - ErrorCodeTokenError(350): Authentication token error.

(11)`api/user/notification`

   - Change notification state.
   - method: POST
   - header:
      - token(String): authentication token
   - param:
      - enable(enable): remote notification for subscription is enable or not
   - return:
      - status(String): status
   - error:
      - ErrorCodeTokenError(350): Authentication token error.

(12)`api/user/add_feedback`

   - Add a feedback.
   - method: POST
   - param:
      - type(int): type of faceback
      - content(String): content of feedback
      - contact(String): contact way of sender
   - return:
      - fdid(String): physical id of this feedback

(13)`api/user/verification_code`

   - Send a verification code to user's email for modifying password.
   - method: POST
   - param:
      - email(String): email of an account
   - return:
      - status(String): status
   - error:
      - ErrorCodeMailNotExist(360): This email is not exist in database.

(14)`api/user/change_password`

   - Modify password by submitting verification code.
   - method: POST
   - param:
      - email(String): email of an account
      - password(String): new password of this account
      - vertificationCode(String): verification code
   - return:
      - status(String): status
   - error:
      - ErrorCodeMailNotExist(360): This email is not exist in database.
      - ErrorCodeInvalidVerification(343): Verification code is error.
      - ErrorCodeVerificationExpiration(344): Verification code is out of date.

(15)`api/user/upload_image`

   - Upload user avatar.
   - method: POST
   - header:
      - token(String): authentication token
   - param:
      - file(MultipartFile): data of avatar image
   - return:
      - status(String): status
   - error:
      - ErrorCodeTokenError(350): Authentication token error.
      - ErrorCodeAvatarSizeError(346): File size is huge.
      - ErrorCodeAvatarEmpty(345): File is empty.





