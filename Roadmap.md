## v2.0.0 Cleanup
- [ ] Finish publishing to Maven Central and Javadocs [In Progress]

## v2.1.0
- [ ] Merge Travis and Gitlab CI [In Progress]
- [ ] Clean up integration tests, add more integration test runs
- [ ] Define a good format for all Javadoc
- [ ] Create documentation page
- [ ] Clean up code quality and maintainability issues
- [ ] Handle complex password hashing schemes
- [ ] Add Azure Cosmos DB integration
- [ ] Allow database provider to be customizable (AWS/Azure)
- [ ] Optionally request a CAPTCHA when creating a user [can be pushed to v2.2.0]
- [ ] Create a Helm chart
- [ ] Deploy v2.1.0!

## v2.2.0
- [ ] New Endpoint: Batch Create Users
- [ ] New Database Provider: Google Cloud

## Misc
- [ ] Build `thunder-manager` to automate Thunder depolyments
- [ ] Build `thunder-portal` that will allow for sign-ups, deployment, and customization (+ billing, dashboard)

### Eventual (End Goal) Desired Configuration Layout:

```yaml
# Property validation
properties:
  - name: myProperty
    type: [string|integer|boolean|double|list|map|object]

# Email verification
email:
  enabled: [true|false]
  provider: [ses|custom]
  endpoint:
  region:
  from:
  messageOptions:
    successHtml:
    verificationHtml:
    verificationText:
    urlPlaceholder:

# Database information
database:
  provider: [dynamo|cosmos|google]
  endpoint:
  region:
  tableName:

# Approved auth credentials
approvedKeys:
  - application:
    secret:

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