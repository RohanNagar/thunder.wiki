There are a few [Node.js](https://nodejs.org/en/) scripts that make it more convenient to test Thunder or perform a single operation. These scripts are located in the `scripts/` directory.

> Note: These scripts were last tested on Node.js version 9.4.0

#### How to get started:
1. [Install Node.js/NPM](#install-nodejsnpm)
2. [Install Packages](#install-packages)
3. [Run Available Scripts](#available-scripts)

## Install Node.js/NPM
> Note: If you have already run the `scripts/tools/bootstrap.sh` script, Node.js/NPM should already be installed.

First, install [Node.js](https://nodejs.org/en/) and [NPM](https://www.npmjs.com/) using [Homebrew](https://brew.sh/) on macOS. If you are on Windows or Linux, please check out the Node.js [documentation](https://nodejs.org/en/download/package-manager/) for installation instructions.

```bash
$ brew install node
```

## Install Packages

The scripts require certain packages that can be found listed in `scripts/package.json`. To install these packages, navigate to the `scripts/` directory and install them using NPM.

```bash
$ cd scripts/

$ npm install
```

## Available Scripts

Currently, there is a comprehensive integration testing script and a script to run individual operations. Each one is described in more detail below.

- [JSON File](#json-file)
- [Integration Testing](#integration-testing)
- [Single Operations](#single-operations)
  - [Create User](#create-user)
  - [Get User](#get-user)
  - [Update User](#update-user)
  - [Delete User](#delete-user)
- [HTTPie Commands](#httpie-commands)

### JSON File

By default, some user information for the scripts are taken from the `scripts/resources/user_details.json` file. You can modify this file to change the information that the scripts use, or you can provide your own file and pass it as a command line argument to the scripts. Use the [default file](https://github.com/RohanNagar/thunder/blob/master/scripts/resources/user_details.json) as a reference when creating your own.

### Integration Testing

The main testing file is `scripts/src/test-runner.js`. This script will test all of the endpoints to make sure that they complete successfully and return the correct status code. Use the `-h` option to see a help message and determine if you need to supply additional arguments. These arguments are described in the table below.

|Flag|Description|Default Value|
|:------------------:|:-------------------------------------------------------------------------------------------------------------:|:-----------------------:|
|-h|Display a help message and exit.|----|
|-v|Display the version of the script and exit.|----|
|-f|The JSON file containing user details to test.|`user_details.json`|
|-e|The endpoint to connect to the running instance of Thunder.|`http://localhost:8080`|
|-a|The basic authentication credentials in the form `{app_name}:{app_secret}`.|`application:secret`|
|-vb|Increase the output verbosity.|`False`|

Run the script using the following command (supplying the optional arguments if needed):

```bash
$ node scripts/src/test-runner.js -f <filename> -e <endpoint> -a <auth> -vb
```

> Be sure to remove the arguments that are not needed! Also, if using an optional argument, be sure to replace the entire `<argname>`, including the brackets.

#### Bash Script

An even easier way to run the full integration test is by using the [bash script](https://github.com/RohanNagar/thunder/blob/master/scripts/tools/integration-tests.sh), `scripts/tools/integration-tests.sh`. This script will start Thunder, run the `test-runner.js` script with the default argument values, then stop Thunder and report success or failure.

### Single Operations

Each of Thunder's endpoints can be called directly using the `scripts/src/run-thunder-command.js` script. This provides more convenience when needing to do a single operation, either during testing or in production.

Each command (either `create`, `get`, `update`, or `delete`) has the following optional arguments.

|Flag|Description|Default Value|
|:------------------:|:-------------------------------------------------------------------------------------------------------------:|:-----------------------:|
|-h|Display a help message and exit.|----|
|-e|The endpoint to connect to the running instance of Thunder.|`http://localhost:8080`|
|-a|The basic authentication credentials in the form `{app_name}:{app_secret}`.|`application:secret`|
|-vb|Increase the output verbosity.|`False`|

Additionally, each command has their own set of arguments, both required and optional. Read below for more information on the individual commands.

#### Create User

To create a user, you can optionally supply the filename of the JSON file containing the details of the user to create. By default, the filename value is `scripts/resources/user_details.json`.

```bash
$ node scripts/src/run-thunder-command.js -e <endpoint> -a <auth> -vb create -f <filename>
```

#### Get User

To get a user, you must supply the email and password of the user to get as positional arguments.

```bash
$ node scripts/src/run-thunder-command.js -e <endpoint> -a <auth> -vb get <email> <password>
```

#### Update User

To update a user, you must supply the email and password of the user to update as positional arguments. You can also optionally supply the filename of the JSON file containing the details of the user to create. By default, the filename value is `scripts/resources/user_details.json`.

```bash
$ node scripts/src/run-thunder-command.js -e <endpoint> -a <auth> -vb update <email> <password> -f <filename>
```

#### Delete User

To delete a user, you must supply the email and password of the user to delete as positional arguments.

```bash
$ node scripts/src/run-thunder-command.js -e <endpoint> -a <auth> -vb delete <email> <password>
```

### HTTPie Commands

Alternatively, you can run the commands using [HTTPie](https://github.com/jkbrzt/httpie) to test each of the available endpoints.
Simply replace the brackets with the appropriate information and run the command via the command line.

- `http -a {application}:{secret} GET localhost:8080/users?email={email} password:{password}`
- `http -a {application}:{secret} POST localhost:8080/users < {filename}`
- `http -a {application}:{secret} PUT localhost:8080/users < {filename} password:{password}`
- `http -a {application}:{secret} DELETE localhost:8080/users?email={email} password:{password}`