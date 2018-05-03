## v2.0.0
- [x] Make User object general
- [x] More User object tests
- [x] Fix config syntax style
- [ ] Move validation to single class
- [x] Property validation
- [ ] HTTPS support **[In Progress]**
- [ ] Upgrade JUnit version to v5
- [x] Customizable HTML templates
- [ ] Ability to turn on or off email verification
- [x] Customizable email messages
- [ ] Publish JavaDocs
- [ ] Create template/script that can create a K8s cluster
- [ ] Set up pipeline to deploy Thunder to existing K8s cluster
- [ ] Publish client library on Maven Central
- [ ] Update documentation everywhere
- [x] Include dynamic URLs in email messages
- [ ] Configuration option for URL placeholder in custom HTML
- [ ] Deploy v2.0.0!

## v2.1.0
- [ ] Add Azure Cosmos DB integration
- [ ] Add Google Cloud Platform DB integration
- [ ] Allow database provider to be customizable (AWS/Azure/GCP)
- [ ] Deploy v2.1.0!

## Misc
- [ ] Build `thunder-manager` to automate Thunder depolyments
- [ ] Build `thunder-portal` that will allow for sign-ups, deployment, and customization (+ billing, dashboard)

### Eventual Desired Configuration Layout:

```yaml
# Additional user properties
propertyValidation: true
properties:
  - name: facebookAccessToken
    type: string

# Enable or disable email verification
emailVerification: false

# Information to access DynamoDB
dynamo:
  endpoint:
  region:
  tableName:

# Information to access SES
ses:
  endpoint:
  region:
  from: noreply@sanctionco.com

# Approved Application Authentication Credentials
approvedKeys:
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