### User enpoints are:
1. ```/api/user```
##### Header must have ```Token``` key
Returns user JSON
```
{
"name": "John",
"surname":"Doe",
"workdays": 4,
"weekdays": 3,
"firstwork": "24.03.2020",
"avatar": "<url_image>",
"email": "john.doe@gmail.com",
"phone": "+12345678901",
"groups": [<string_array_of_group_ids]
}
```
