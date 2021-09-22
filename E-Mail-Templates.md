There are several email templates that you can modify to your hearts content. Here you'll find the documentation for the email templates variables available for use. These templates use [Liquid](https://shopify.github.io/liquid/tags/variable/) for rendering. You can insert the variable raw using `{{ VariableName }}`.

## Maintenance Email

| Variable    | Description                                   |
|-------------|-----------------------------------------------|
| ServiceName | The name of the service being worked on       |
| StartedDate | Date/Time the maintenance will start          |
| EndedDate   | Date/Time the maintenance will end            |
| Description | Description of the maintenance                |
| CreatedAt   | Time the maintenance notification was created |
| Attachments | Array of Attachment links                     |

## Maintenance Message Email

| Variable               | Description                                   |
|------------------------|-----------------------------------------------|
| ServiceName            | The name of the service being worked on       |
| MaintenanceStartedDate | Date/Time the maintenance will start          |
| MaintenanceEndedDate   | Date/Time the maintenance will end            |
| MaintenanceDescription | Description of the maintenance                |
| MaintenanceCreatedAt   | Time the maintenance notification was created |
| MaintenanceAttachments | Array of Attachment links                     |
| Message                | The new maintenance message                   |
| CreatedAt              | Time the maintenance message was generated    |
| Attachments            | Array of Attachment links                     |
