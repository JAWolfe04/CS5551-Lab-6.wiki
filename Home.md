* [Team Details](#Team-Details)
* [Objectives](#Objectives)
* [Features](#Features)
* [Steps](#Steps)
* [Youtube Video](#Youtube-Video)
* [Configuration](#Configuration)
* [Limitations](#Limitations)
* [References](#References)

# Team Details
<table>
    <tr>
        <th>Student</th>
        <th>Email</th>
        <th>Github ID</th>
        <th>Class ID</th>
    </tr>
    <tr>
        <td>Jonathan Wolfe</td>
        <td>jawhf4@mail.umkc.edu</td>
        <td>JAWolfe04</td>
        <td>28</td>
    </tr>
    <tr>
        <td>Bill Yerkes</td>
        <td>wy2n6@mail.umkc.edu</td>
        <td>BillYerkes</td>
        <td>31</td>
    </tr>
</table>

# Objectives
* Should include both wiki link and a 2-minute video link about the work done
* Understand the source code – app.js, note.js
    * Apply what you have learned by creating a new CRUD API for Customers data with some fields like customer_id, customer_name, customer_email etc. Create methods for adding a new customer, listing all the customers, updating a customer and deleting a customer.
    * Perform the exercise using Yargs Module.
* No UI is needed, create functions using the given source code & express framework

# Features
* Allows the ability to create a local customer database via the command line
* The application is invoked via node app.js [command] {optional inputs}
* Customers can be added with id, name and email by, add --id="customerID" --name="customerName" --email="customerEmail"
* Customer information can be retrieved by, get --id="customerID"
* A customer list can be produced with, list
* A customer can be removed from the system by, remove --id="customerID"

# Steps
### Creation of Project Files and Importing Modules
The first step was to create a project and initialize it with "npm init" to generate the package.json, which allows specification of dependent modules. Within the package.json, dependencies was added with the yargs module to allow the application to interact with the command line.  
customer.json
```json
"dependencies": {
  "yargs": "^4.7.1"
}
```
After this, the node_modules was installed with "npm install".
Then 2 javascript files, "app.js" and "customerMiddle.js", and 1 json file, "customer.json". The app.js file will process messages from the console and route them to customerMiddle to be processed and either stored or retrieve the appropriate info. The customer.json is a json containing all of the customer information. The customer.json is initialized with [] to hold the customer info as an array. The customerMiddle.js will be interacting this local files so we import the fs module:  
customerMiddle.js
```javascript
const fs =  require('fs');
```
The app.js will be interacting with the console so we are using yargs module to work with these commands. The app.js will also be calling functions from customerMiddle.js, so this module must also be imported:  
app.js
```javascript
const yargs = require('yargs');
const middle = require('./customerMiddle.js');
```
### Creating all required methods
We will be adding, removing, getting and listing information about customers as well as logging this info to the console; so we will need to create methods for each one of these.  
app.js:
```javascript
const addCustomer = (id, name, email) => { };
const getCustomer = (id) => { };
const listCustomers = () => { };
const removeCustomer = (id) => { };
const logCustomer = (customer) => { };
module.exports = {
    addCustomer, getCustomer, listCustomers, removeCustomer, logCustomer
};
```
In the customerMiddle.js, we will be interpreting commands and calling the appropriate functions:  
customerMiddle.js
```javascript
const argv =  yargs;
const command = yargs.argv._[0];
if (command === 'add') {

} else if (command === 'get') {

} else if (command === 'list') {

} else if (command === 'remove') {

} else {
    console.log('command note recognized');
};
```

### Setting Up Command Interface
At this point, we need to provide a means of providing a help menu and interpreting commands by giving yargs some definitions. We will be using customer id, name and email; so we need to make a definition for each. Each will have a descriptor to tell what it is, an alias to use in the command and none of them are optional:  
app.js
```javascript
const idOptions = {
    describe: 'Customer ID',
    demand : true,
    alias : 'id'
};

const nameOptions = {
    describe: 'Customer name',
    demand : true,
    alias : 'name'
};

const emailOptions = {
    describe: 'Customer email',
    demand : true,
    alias : 'email'
};
```
Now we attach these definations to the yargs by adding the functions to the yargs we used in the previous step:  
app.js
```javascript
const argv =  yargs
    .command('add', 'Add a Customer', {
        id: idOptions,
        name: nameOptions,
        email: emailOptions
    })
    .command('get', 'Get customer information', {
        id: idOptions
    })
    .command('list', 'List all customer IDs')
    .command('remove', 'Remove a Customer', {
        id: idOptions
    })
    .help()
    .argv;
```

### File Opening and Saving
At this point, the commands can be entered, but nothing happens unless it is an invalid command or help. We will need to interact with the local json file and provide the logic for each command. First we will provide a method for retrieving the data:  
customerMiddle.js
```javascript
const fetchCustomers = () => {
    try {
        const customerString = fs.readFileSync('customer.json');
        return JSON.parse(customerString);
    } catch (e) {
        console.log(e);
        return [];
    }
};
```
Then we will provide a way to save to the file:  
customerMiddle.js
```javascript
const saveCustomers = (customers) => {
    fs.writeFileSync('customer.json',JSON.stringify(customers));
};
```

### Add Command
Now we need to provide the logic to route from the command to interacting with the local file. We will start by adding the routing from the command to the middleCustomer.js add function in the:  
app.js
```javascript
if (command === 'add') {
    const customer = middle.addCustomer(argv.id, argv.name, argv.email);

    if(customer) {
        middle.logCustomer(customer);
    } else {
        console.log("This Customer already exists");
    }
}
```
In the customerMiddle.js, add will be receiving the info and saving it to file:  
customerMiddle.js
```javascript
const addCustomer = (id, name, email) => {
    const customers = fetchCustomers();
    const customer = { id, name, email };

    const duplicateCustomer =  customers.filter((customer) => {
        return customer.id === id;
    });

    if (duplicateCustomer.length === 0) {
        customers.push(customer);
        saveCustomers(customers);
        return customer;
    };
};
```

### Get Command
Now we will get the info of a customer to print to the console from the customer ID:  
app.js
```javascript
if (command === 'get') {
    const customer = middle.getCustomer(argv.id);

    if(customer) {
        middle.logCustomer(customer);
    } else {
        console.log('Customer not found')
    }
}
```
In customerMiddle.js, we need to get the customers, find all customers with matching ids and return the first match:  
customerMiddle.js
```javascript
const getCustomer = (id) => {
    const customers = fetchCustomers();

    const matchingCustomers =  customers.filter((customer) => {
        return customer.id === id;
    });

    return matchingCustomers[0];
};
```

### List Command
This command is straight forward by retrieving all customer data and printing it to the console:  
app.js
```javascript
if (command === 'list') {
    const customers = middle.listCustomers();

    customers.forEach(customer => {
        middle.logCustomer(customer);
    });
}
```
customerMiddle.js
```javascript
const listCustomers = () => {
    return fetchCustomers();
};
```

### Remove Command
In the app.js, we call the customerMiddle.js removeCustomer function and return whether the removal was successful:  
app.js
```javascript
if (command === 'remove') {
    const removed = middle.removeCustomer(argv.id);

    if(removed) {
        console.log('Customer removed');
    } else {
        console.log('Unable to find customer');
    }
}
```
In customerMiddle.js, we get all customers then filter the list to exclude customers with the matching id. We then save the filtered list to the file and return whether the customer was removed by comparing if the list length has changed:  
customerMiddle.js
```javascript
const removeCustomer = (id) => {
    const customers = fetchCustomers();

    const filteredCustomers = customers.filter(customer => {
        return customer.id !== id;
    });

    saveCustomers(filteredCustomers);

    return filteredCustomers.length !== customers.length;
};
```

### Logging Command
For this function, we want to show the customer id, name and email separated by a divider:  
customerMiddle.js
```javascript
const logCustomer = (customer) => {
    console.log('----------------------------------------');
    console.log(`ID: ${customer.id}`);
    console.log(`Name: ${customer.name}`);
    console.log(`Email: ${customer.email}`);
    console.log('----------------------------------------');
};
```

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/zwrk5YsJOUk/0.jpg)](https://www.youtube.com/watch?v=zwrk5YsJOUk)

# Configuration
This lab does not require any configurations.

# Limitations
* There is no UI thus all operations are performed on command line.

# References
All information was taken from the [lab presentation](https://umkc.app.box.com/s/67mez72qjvx0n26fdb7xg25bqdk5qcef) and [lab source](https://umkc.box.com/s/kr0i32okj9w65cf3b8xzdzyquq4tftm7).