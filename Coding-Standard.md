# Coding Standards: (Node.js)
## Naming Conventions:
### Use lowerCamelCase for variables, properties and function names
Variables, properties and function names should use lowerCamelCase. They should also be descriptive. Single character variables and uncommon abbreviations should generally be avoided.

For Example:
var adminUser = db.query(‘SELECT * FROM users …’);

For Boolean type variable start with “is/has/have”. (if it’s not necessary then you can use general naming convention).

Example -> var isClicked = true

### Use UpperCamelCase for class names:
Class names should be capitalised using UpperCamelCase.

For Example:

function BankAccount() {

}

### Use UPPERCASE for Constants
Constants should be declared as regular variables or static class properties, using all uppercase letters.

For Example:

var SECOND = 1 * 1000;

function File() {

}

File.FULL_PERMISSIONS = 0777;

## Variables
### Object / Array creation
Use trailing commas and put short declarations on a single line. Only quote keys when your interpreter complains:

var a = ['hello', 'world'];

var b = {
  good: 'code',
  'is generally': 'pretty',
};

## Conditionals
## Use the === operator
Programming is not about remembering stupid rules. Use the triple equality operator and it will work just as expected.

var a = 0;

if (a !== '') {

  console.log('winning');

}

## Use descriptive conditions
Any non-trivial conditions should be assigned to a descriptively named variable or function:

var isValidPassword = password.length >= 4 && /^(?=.*\d).{4,}$/.test(password);

if (isValidPassword) {

  console.log('winning');

}

## Functions
### Write small functions
Keep your functions short. A good function fits on a slide that the people in the last row of a big room can comfortably read.
### Return early from functions
To avoid deep nesting of if-statements, always return a function’s value as early as possible.

function isPercentage(val) {

  if (val < 0) {

    return false;

  }

  if (val > 100) {

    return false;

  }

  return true;

}

### Method chaining
One method per line should be used if you want to chain methods. You should also indent these methods so it’s easier to tell they are part of the same chain.

User
.findOne({ name: ‘foo’ })
.populate(‘bar’)
.exec(function(err, user) {
return true;
});

## Comments
### Use slashes for comments
Use slashes for both single line and multi line comments. Try to write comments that explain higher level mechanisms or clarify difficult segments of your code. Don’t use comments to restate trivial things.

// 'ID_SOMETHING=VALUE' -> ['ID_SOMETHING=VALUE',
 
// 'SOMETHING', 'VALUE']

var matches = item.match(/ID_([^\n]+)=([^\n]+)/));

// This function has a nasty side effect where a failure to 

// increment a redis counter used for statistics will 

// cause an exception. This needs to be fixed in a later iteration.

function loadUser(id, cb) {

  // ...

}

var isSessionValid = (session.expires < Date.now());

if (isSessionValid) {

  // ...

}