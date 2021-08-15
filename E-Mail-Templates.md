There are several email templates that you can modify to your hearts content. Here you'll find the documentation for the email templates variables available for use. These templates use [Liquid](https://shopify.github.io/liquid/tags/variable/) for rendering. You can insert the variable raw using `{{ VariableName }}`.

## Maintenance Email

| Variable    | Description                                   |
|-------------|-----------------------------------------------|
| ServiceName | The name of the service being worked on       |
| StartDate   | Date/Time the maintenance will start          |
| Description | Description of the maintenance                |
| CreatedAt   | Time the maintenance notification was created |

## Maintenance Message Email

| Variable               | Description                                   |
|------------------------|-----------------------------------------------|
| ServiceName            | The name of the service being worked on       |
| MaintenanceStartDate   | Date/Time the maintenance will start          |
| MaintenanceDescription | Description of the maintenance                |
| MatinenanceCreatedAt   | Time the maintenance notification was created |
| Message                | The new maintenance message                   |
| CreatedAt              | Time the maintenance message was generated    |
