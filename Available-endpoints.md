Welcome to the languageWebs wiki!

## Authentication

- POST `/auth/register`
### Request Body
```
{
  firstName: String
  lastName: String
  email: String
  userPassword: String
  role: String
}
```
- GET `/auth/authenticate`
### Request Body
```
{
  email: String
  userPassword: String
}
```
## Contract
- GET `/contracts/storage/upload-uri`

Request Param : `fileName`
### Response
```
{
  url: String
  fileName: String
}
```
- GET `/contracts`

Request params
```
{
  contractStatuses: String[],
  contractedUserId: String,
  requestUserId: String,
  page: int,
  pageSize: int,
  sortOrder: String ASC | DESC,
  modifiedAt: sortCriteria
}
```
### Response
```
{
  contractsDto:
  [
    id: Long,
    contractedUserId: String,
    requestDto: RequestDto,
    filePath: String,
    createdAt: DateTime,
    modifiedAt: DateTime,
    status: String,
    dueDate: Long,
  ...
  ]
}
```
- PUT `/contracts/{contractId}`
### Request Body
```
{
  filePath: String,
  status: String,
  dueDate: Long
}
```