# 1. Ruralis Assignment

## Backend Review

We are facing a serverless backend that stores data in Dynamo, that is a very cheap database when used properly and can mislead developers that comes from a sql background.

Dynamo is a key/value db that can perform really well in terms of cost, but it sets some serious constraint in terms of data access and it's not a good fit for every application. Indeed it requires a strict design based on the use cases cause it doesn't have the flexibility of a sql database.

One of these constraint is of course the way data can be accessed: using the scan operation to return data will result in a long operation, since it needs to read the entire database every time. Takes longer and it costs more then a query/get operation.

For a database that needs to filter information for a range of time it's a common practice to use global secondary indexes, so I'd expect a table structure similar to this one:

```json
{
  "PK": "<uuid>",
  "SK": "DATE:2026-12-31",
  "GSI1_PK": "ORGANISATION_ID:<uuid>",
  "GSI1_SK": "DATE:2025-12-31",
  ...
}
```

So you can query like:

```ts
const result = await dynamodb.query({
  TableName: "admin-dashboard-guest-bookings-table",
  IndexName: "filterByOrganisationId",
  KeyConditionExpression: "GSI1_PK = :pk AND GSI1_SK BETWEEN :start AND :end",
  ExpressionAttributeValues: {
    ":pk": "ORGANISATION_ID:6f4ada0c-c582-488d-bfca-506f0fa79e53",
    ":start": "2025-12-24",
    ":end": "2025-02-07",
  },
});
```

The organisation id is needed so you don't leak the data from different sets of users, it can be a user group or anything else.

## Frontend Review

Frontend call the backend to get all the bookings it needs, (hopefully the backend filters it by client id/organisation id), filtering then in the frontend. This is wrong on different layers, you request more data then you actually need, paginating it in the frontend as well.

## Review of the problem

The 413 is probably not coming from dynamo, since it cuts the request to a maximum of 1 MB, so it's probably coming from some load balancer, api gateway or reverse proxy.

The solution to this problem would be to paginate the request in the backend first, but also check what data is the backend returning to the frontend, maybe the guest metadata is too large for each row and is sending data that the frontend don't need (based on the content would be useful to separate this metadata in another api requests and limit what the original api is returning).

## Fix

The fix should probably consists in paginating the requests.

Pagination using dynamo it's super simple:

- the frontend makes a request using a limit of how many rows it wants (max to 50)
- the backend send the `lastEvaluatedKey` to the frontend as part of the response
- the frontend should send the `lastEvaluatedKey` back to the backend to know where the query should start from

# 2. Developer Tooling & Workflow

I usually work using nvim, I have my own setup and it works pretty great. I do have copilot integrated in my IDE and I do use claude code from time to time based on the task I am performing, usually to make questions regarding AWS or infra related stuff. But the content that comes from these tools is usually low quality and need to be checked, especially cause I work on a distributed environment so it's pretty hard to give it a full context about what's happening.

We did integrate claude to our pipeline to check failures and give us a report on what is failing, and we have AWS Q to debug errors using tracings as well, pretty good to have a inch about what's coming.
