> [Wiki](home) ▸ [API Reference](API-Reference) ▸ **Schema**

Schemas in Couch Cushion are the bread and butter of defining your models and
how they behave. They provide you with the ability to define computed properties
and methods, as well as the general structure of your documents.

There are a couple of different ways to define schemas. One way is through
object notation when you define your model:

```javascript
var cushion = require('couch-cushion');

// The object supplied as the second argument is the schema.
cushion.model('Book', {
    title: String,
    author: String,
    currentPageNumber: { field: Number, default: 1 },
    pages: Array,
    type: { field: 'constant', value: 'book' }
});

```

Using this method you can quickly create a schema that is structure to your
liking. However, you can create a much more flexible and usable model by
defining a full schema:

```javascript

// The base is defined the same as before
var BookSchema = new cushion.Schema({
    title: String,
    author: String,
    currentPageNumber: { field: Number, default: 1 },
    pages: Array,
    type: { field: 'constant', value: 'book' }
});

// However, through manipulating the schema object itself we can do more things
// than before...

BookSchema.compute('currentPage', function() {
    // Arrays and objects are special, in that their values have to be accessed
    // via the `_` property.
    return this.pages._.[this.currentPageNumber];
});

// When we close a book we have to start over from the beginning. :P
BookSchema.method('close', function() {
    this.currentPageNumber = 1;
});


// Finally we define our model using the schema we just created.
cushion.model('Book', BookSchema);
```


## Methods

### <a href="Schema#m_schema" name="m_schema">#</a> Schema(*schema*)

Construct a new schema.

**Parameters**:

* *schema* {Object} - An object that represents the schema.


### <a href="Schema#m_compute" name="m_compute">#</a> Schema.compute(*name*, *getter*[, *setter*])

Add a computed property to a schema.

**Parameters**:

* *name* {String} - The name of the property.
* *getter* {function} - A function used to get the value of the property
* *setter* (opt) {function(val)} - A function used to set the value of the
  computed property.

**Examples**:

```javascript
var UserSchema = new cushion.Schema({
    firstName: String,
    lastName: String,
});

UserSchema.compute('fullName', function() {
    return this.firstName + ' ' + this.lastName;
}, function(value) {
    var names = value.split(' ');
    this.firstName = names[0];
    this.lastName = names[1];
});

var User = cushion.model('User', UserSchema);

var newUser = new User();

newUser.firstName = 'john';
newUser.lastName = 'doe';
console.log(newUser.fullName);  // => 'john doe'
```


### <a href="Schema#m_method" name="m_method">#</a> Schema.method([*name*,] *func*)

Add a method to the schema. A name can be optionally supplied, if not the name
of the function will be used.

**Examples**:

```javascript
var UserSchema = new cushion.Schema({
    username: String,
    password: String,
});

UserSchema.method('setPassword', function(pw) {
    this.password = md5(pw);
});

UserSchema.method(function checkPassword(pw) {
    return md5(pw) === this.password;
});
```


## Properties

### <a href="Schema#p_schema" name="p_schema">#</a> Schema.schema

The base schema object that defines the schema's structure.

### <a href="Schema#p_computed" name="p_computed">#</a> Schema.computed

The computed property definitions for the schema.

### <a href="Schema#p_methods" name="p_methods">#</a> Schema.methods

The method definitions for the schema.