There are a few Python scripts that make it more convenient to test Thunder or perform a single operation. These scripts are located in the `scripts/` directory.

> Note: Python 3 is **required** to run the scripts

## Install Requirements

To get started, install the required Python modules using pip:

```bash
$ pip install -r scripts/requirements.txt
```

## Available Scripts

Currently, there is a comprehensive testing script and individual operation scripts. Each one is described in more detail below.

- [JSON File](#json-file)
- [Testing](#testing)
- [Single Operations](#single-operations)
  - [Get User](#get-user)
  - [Create User](#create-user)
  - [Update User](#update-user)
  - [Delete User](#delete-user)

### JSON File

By default, user information for the scripts are taken from the `scripts/user_details.json` file. You can modify this file to change the information that the scripts use, or you can provide your own file and pass it as a command line argument to the scripts. Use the default file as a reference when creating your own.

### Testing

The main testing file is `scripts/tester.py`. This script will test all of the endpoints to make sure that they complete successfully and return the correct status code. Use the `-h` option to see a help message and determine if you need to supply additional parameters. These parameters are described in the table below.

|        Flag        |                                                  Description                                                  |      Default Value      |
|:------------------:|:-------------------------------------------------------------------------------------------------------------:|:-----------------------:|
|    -h   |                                            Display a help message                                            |           ----          |
|  -f |                                       The JSON file containing user details to test                           |   `user_details.json`   |
|  -e |                                   The endpoint to connect to lightning with                                  | `http://localhost:8080` |
|    -a  |                   The basic authentication credentials in the form `{app_name}:{app_secret}`                  |   `application:secret`  |
| -v   |                          Provides more output information when this flag is supplied                          |          `False`        |

Then, run the script using the following command (supplying the optional parameters as needed):

```bash
$ python scripts/tester.py -f <filename> -e <endpoint> -a <auth> -v
```

### Single Operations

Each of Thunder's endpoints can be called directly using the following scripts. These provide more convenience when needing to do a single operation, either during testing or in production. Use the `-h` option to get more information on the arguments.

#### Get User

```bash
$ python scripts/thunder_requests/get_user.py
```

#### Create User

```bash
$ python scripts/thunder_requests/add_user.py
```

#### Update User

```bash
$ python scripts/thunder_requests/update_user.py
```

#### Delete User

```bash
$ python scripts/thunder_requests/delete_user.py
```