## v1.2
- [x] Improve Testing and build process
- [x] Containerize with Docker and finalize release process
- [ ] Set up pipeline to easily deploy Docker image and configuration into K8s Cluster on AWS
- [x] Return HTML on user verification

## v2.0
- [ ] Allow the `User` object to be configurable using Dropwizard Configuration
- [ ] Allow email validation to be turned on or off through configuration (default to on)
- [ ] Generalize deployment process to allow for multiple deployments
- [ ] Create process to update configuration and restart Thunder

## v2.1
- [ ] Add Azure Cosmos DB implementation

## v2.2
- [ ] Add Google Cloud DB implementation

## Misc
- [ ] Build webpage that will act as a portal and allow for customization (User sign up, billing, dashboard)

### Eventual Desired Configuration Layout:

```yaml
# Additional user properties
user-properties:
  - name: facebookAccessToken
    type: string

# Enable or disable email verification
email-verification: false

# Information to access DynamoDB
dynamo:
  endpoint:
  region:
  table-name:

# Information to access SES
ses:
  endpoint:
  region:
  from: noreply@sanctionco.com

# Approved Application Authentication Credentials
approved-keys:
  - application: lightning
    secret: secret

# Server configuration
server:
  applicationConnectors:
    - type: http
      port: 8080
  adminConnectors:
    - type: http
      port: 8081
  requestLog:
    appenders:
      - type: file
        currentLogFilename: /var/log/thunder/thunder-requests.log
        archivedLogFilenamePattern: /var/log/thunder/thunder-requests-%d.log

logging:
  level: INFO
  appenders:
    - type: file
      currentLogFilename: /var/log/thunder/thunder.log
      archivedLogFilenamePattern: /var/log/thunder/thunder-%d.log
```