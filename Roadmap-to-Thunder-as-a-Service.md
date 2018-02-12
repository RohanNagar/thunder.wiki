Step 1: Finalizing basic Thunder
- [x] Improve Testing and build process
- [ ] Containerize with Docker and finalize release process
- [ ] Set up pipeline to easily deploy Docker image and configuration into AWS

Step 2: Enabling Configuration
- [ ] Allow the `User` object to be configurable using Dropwizard's Polymorphic Configuration
- [ ] Allow email validation to be turned on or off through configuration (default to on)
- [ ] Generalize deployment process to allow for multiple deployments
- [ ] Create process to update configuration and restart Thunder

Step 3: Create Portal
- [ ] Build website that will act as a portal and allow for customization (User sign up, billing, dashboard)

### Desired Configuration Layout:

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