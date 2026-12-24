# Cloud Lab 7 Submission — API Gateway and DynamoDB

Copy this template to `cc-lab-YOUR_ID/lab7/README.md` in your own repository. Follow [the instructions](lab7-instruction.md). Put your screenshots in `lab7/images/` and your three scripts in `lab7/`.

- **Student name:** Ang Panha
- **Student ID:** e20221707
- **Learner Lab user name:** user5620100=ANG_PANHA
- **Date completed:** 24/12/2026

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

1. `Apple / Red` and `Apple / Green` are two separate items. Why does DynamoDB accept two items with the same `Name`? **DynamoDB enforces uniqueness on the full primary key, not the partition key alone. With Name as the partition key and Color as the sort key, Apple / Red and Apple / Green have distinct keys.**
2. Your API's `GET` method sends a `POST` request to DynamoDB. Explain why. **DynamoDB's HTTP API uses POST requests with a JSON body and an X-Amz-Target header (such as GetItem) rather than RESTful GET paths. API Gateway's AWS service integration translates your external GET into that POST.**
3. What does a mapping template do? Use your GET template as the example: where does each value come from? **They rewrite incoming request data into the exact JSON payload DynamoDB expects (such as TableName and Key). I don't have your exact GET template here, so I can't verify its lines—typically TableName is hardcoded (e.g., "Fruits"), Name comes from the path parameter, and Color comes from the query string (often escaped with VTL utilities).**
4. What happened when you called `GET /fruit/Apple` **without** the `color` parameter? Why? **I can't confirm the exact response code from your run without your template and integration setup. Mechanically, if the template inserts an empty/missing Color into Key without a fallback, request mapping or DynamoDB key validation fails (commonly surfacing as a 4xx/5xx integration error).**
5. This API has no server and no Lambda function. Name one advantage and one limit of integrating API Gateway directly with DynamoDB. **Advantage: Lower latency and no Lambda execution cost for simple CRUD reads/writes. Limit: Weak support for custom validation, multi-step orchestration, and clean error translation compared to code.**

## Problems and how I solved them (optional)

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

## Clean up

- [x] `FruitsAPI` deleted.
- [x] `Fruits` table deleted.
