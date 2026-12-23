# Cloud Lab 7 Submission — API Gateway and DynamoDB

- **Student name:** LOU Chumdararith
- **Student ID:** e20220360
- **Learner Lab user name:** voclabs/user4518472=LOU_Chumdararith
- **API ID / Invoke URL:** `shk40xw00i` (`https://shk40xw00i.execute-api.us-east-1.amazonaws.com/v1`)
- **Date completed:** 2026-12-23

---

## 1. DynamoDB table

![Fruits table](images/01-dynamodb-table.png)

## 2. Table items

![Items in the Fruits table](images/02-dynamodb-items.png)

## 3. REST API resources

![API resources and methods](images/03-api-resources.png)

## 4. GET mapping template

![GET mapping template](images/04-get-mapping-template.png)

## 5. POST /fruit

![POST request](images/05-post-request.png)

## 6. GET /fruit/{name}

![GET request](images/06-get-request.png)

## 7. Stage and Invoke URL

![Stage v1](images/07-stage.png)

## Scripts

- [populate_table.py](populate_table.py)
- [get_fruit.py](get_fruit.py)
- [add_fruit.py](add_fruit.py)

---

## Questions

1. The `Fruits` table uses two keys together, `Name` as the partition key and `Color` as the sort key. DynamoDB only needs the pair of `Name` and `Color` to be unique, not `Name` by itself. So `Apple / Red` and `Apple / Green` count as two separate items.
2. DynamoDB's API expects every action, even reading data, to come in as an HTTP `POST` request with a JSON body. So when someone hits my `GET /fruit/{name}` endpoint, API Gateway sends a `POST` request with the `GetItem` JSON payload to DynamoDB.
3. A mapping template turns the incoming request into the JSON format DynamoDB wants. In my `GET` template, `"TableName"` is just written in as `"Fruits"`, `"Name"` comes from the `{name}` path parameter using `$input.params('name')`, and `"Color"` comes from the `color` query string using `$input.params('color')`.
4. When I called `GET /fruit/Apple` without `color`, I still got HTTP `200`, but DynamoDB sent back a `ValidationException` saying the key attribute `Color` can't be an empty string. I checked the **Required** box on `color`, but I didn't turn on request validation in API Gateway, so it passed the request through with an empty string for `color`.
5. One good thing about connecting API Gateway straight to DynamoDB is it's faster and cheaper because there's no Lambda function or server in between. The downside is you're stuck writing VTL mapping templates, so anything beyond simple reads and writes gets clunky pretty fast.

## Clean up

- [x] `FruitsAPI` deleted.
- [x] `Fruits` table deleted.
