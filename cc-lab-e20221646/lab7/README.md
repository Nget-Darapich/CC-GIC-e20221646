# Cloud Lab 7 Submission — API Gateway and DynamoDB

Copy this template to `cc-lab-YOUR_ID/lab7/README.md` in your own repository. Follow [the instructions](lab7-instruction.md). Put your screenshots in `lab7/images/` and your three scripts in `lab7/`.

- **Student name:** Nget Darapich
- **Student ID:** e20221646
- **Learner Lab user name:** voclabs/user5622976=NGET_DARAPICH
- **Date completed:** 24/12/2016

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

1. `Apple / Red` and `Apple / Green` are two separate items. Why does DynamoDB accept two items with the same `Name`?
2. Your API's `GET` method sends a `POST` request to DynamoDB. Explain why.
3. What does a mapping template do? Use your GET template as the example: where does each value come from?
4. What happened when you called `GET /fruit/Apple` **without** the `color` parameter? Why?
5. This API has no server and no Lambda function. Name one advantage and one limit of integrating API Gateway directly with DynamoDB.

## Answers

1. **Duplicate `Name` in DynamoDB:** The table uses a composite primary key made of `Name` (partition key) and `Color` (sort key). Because DynamoDB only requires the full combination to be unique, `Apple / Red` and `Apple / Green` are treated as two different items.

2. **`GET` sending a `POST` to DynamoDB:** DynamoDB's REST API uses `POST` requests with a JSON body for its actions (like `GetItem` and `PutItem`). API Gateway exposes a clean `GET` endpoint to clients and translates it into the `POST` request DynamoDB expects.

3. **Mapping template (GET example):** A mapping template transforms the incoming request format into the exact JSON payload DynamoDB requires. In the GET template, `"TableName": "Fruits"` is hardcoded, `$input.params('name')` comes from the URL path parameter (`/fruit/{name}`), and `$input.params('color')` comes from the query string parameter (`?color=...`).

4. **`GET /fruit/Apple` without `color`:** It returns an error/validation failure because `color` is marked as **Required** in the Method Request and is part of the table's primary key (`Sort key`). DynamoDB's `GetItem` needs both `Name` and `Color` to look up a specific item.

5. **Direct API Gateway → DynamoDB integration:**
   - **Advantage:** Lower latency and cost—there is no Lambda function to pay for, manage, or wait to cold-start.
   - **Limit:** Less flexibility for complex business logic or validation, since you are limited to API Gateway's VTL mapping templates instead of writing normal code.

## Problems and how I solved them (optional)

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

## Clean up

- [x] `FruitsAPI` deleted.
- [x] `Fruits` table deleted.
