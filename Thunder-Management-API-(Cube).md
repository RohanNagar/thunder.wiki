The Thunder Management API (tentatively named `cube` - comes from merging `cloud` and `kube`) will be responsible for managing Thunder as a Service. It should be aware of users of Thunder and their deployments of Thunder across multiple cloud providers (AWS, Azure, GCP).

**TODO** Research to see if some of this functionality already exists.

## Requirements

### Users
* Cube will use Thunder to hold User information. Thunder should run on Thunder!
* The user object should have properties to keep track of which deployments are theirs and billing information.

### Deployments
* May need to be a separate database to store deployment information

### API
* Should be able to call Cube's Thunder instance to get user information
* Call Cube's API to get:
  * billing information
  * detailed information about a deployment