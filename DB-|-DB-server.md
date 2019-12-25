# Database server API

<table>
    <tr>
        <td><strong>Action</strong></td>
        <td><strong>URL <code>http://server_path</code></strong></td>
        <td>Method</td>
    </tr>
</table>

<details hidden markdown="1">
<summary>
    <table>
    <tr>
        <td><strong>Create user</strong></td>
        <td><code>/user_sign_up</code></td>
        <td>POST</td>
    </tr>
    </table>
</summary>
<br>

**Request**
```
{
    "email": str, 
    "name": str, 
    "phone number": str, 
    "password": str 
}
```

**Response**
``` 
{
    "user_id": int 
}
```
</details>

<details hidden markdown="1">
<summary>
    <table markdown="1">
    <tr>
        <td><strong>Check user</strong></td>
        <td><code>/user_check_password</code></td>
        <td>GET</td>
    </tr>
    </table>
</summary>
<br>

**Request**
``` 
{
    "email": str, 
    "password": str
}
```
**Response**
``` 
{
    "user_id": int 
}
```
</details>

<details hidden markdown="1">
<summary>
    <table markdown="1">
    <tr>
        <td><strong>Get items</strong></td>
        <td><code>/items</code></td>
        <td>GET</td>
    </tr>
    </table>
</summary>
<br>

**Request**
``` 
{}
```
**Response**
``` 
{
    "categories": [{
                    "category_id": int, 
                    "name": str, 
                    "items_id": [int]
                   }]
    "items": {
               "item_id": str
             }
}
```
</details>

<details hidden markdown="1">
<summary>
    <table markdown="1">
    <tr>
        <td><strong>Get posts</strong></td>
        <td><code>/posts</code></td>
        <td>GET</td>
    </tr>
    </table>
</summary>
<br>

**Request**
``` 
{
    "city_id": int, 
    "time_from": str, 
    "time_to": str, 
    "categories_id": [int], 
    "items_id": [int]
}
```
**Response**
``` 
{
    "posts": [{
                "post_id": int, 
                "user_id": int, 
                "time_from": str, 
                "time_to": str, 
                "location_id": int,
                "description": str,
                "category_id": [int]
                "items_id": [int]
              }]
    "users": {
               "user_id": {
                            "name": str,
                            "phone_number": str
                          },
             }
    "locations": {
                   "location_id": {
                                    "region_id": int,
                                    "address": str,
                                    "longitude": double,
                                    "latitude": double
                                  }
                 }
    "regions": {
                 "region_id": {
                                "name": str
                              }
               }
}
```
</details>

<details hidden markdown="1">
<summary>
    <table markdown="1">
    <tr>
        <td><strong>Something wrong</strong></td>
        <td><code>/*</code></td>
        <td>GET/PUT/POST</td>
    </tr>
    </table>
</summary>
<br>

**Request**
``` 
{}
```
**Response**
``` 
{
    "error": str
}
```
</details>

# Database architecture
![image](https://drive.google.com/uc?export=view&id=18R-XAwqOLxwGcvLkoVmqv7GY6e6ylb9K)

