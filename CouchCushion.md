> [Wiki](home) ▸ [Api Reference](API-Reference) ▸ **CouchCushion**

The base object that you get back when you `require('couch-cushion')`. It provides the core interface for dealing with different Schemas, Models, and interacting with the installed adapter.

### <a href="CouchCushion#cc_connect" name="cc_connect">#</a> CouchCushion.**connect**(*options*)

This is method is simply a proxy to the connect method that is provided by
whichever adapter is currently installed. All adapters should have a connection
function that is used to provide and store connection information for the
database that it is meant to connect to.

An example of this function being used to connect to a Couchbase bucket through
the [Couchbase Adapter](https://github.com/jfelsinger/cushion-adapter-couchbase):

```javascript
var CouchCushion = require('couch-cushion'),
    adapter = require('cushion-adapter-couchbase');

cushion.install(adapter);

cushion.connect({
    host: 'couchbase://localhost',
    bucket: 'dev'
});
```

### <a href="CouchCushion#cc_get" name="cc_get">#</a> CouchCushion.**get**(*id*, *cb*[, *model*[, *db*]])

This method requires an adapter and is used to get a document from whichever
adapter is installed at the time that it is called. It is an asyncronous method
and returns the data it gets back as an argument to a callback function.

**Parameters**:

* *id* {string} - The id/key of the document to return.
* *cb* {function(err, model, res)} - A callback function that is supplied an error or
  a model set to the returned data, as well as the original response from the
  adapter if there is one.
* *model* (opt){string|Model} - What type of model to return, this can be optional
  if the returned data has a `type` property that is set to a valid Model.
* *db* (opt) - Which adapter to use for getting data. This defaults to the
  adapter that is currently installed, if there is one.

**Examples**:

Retrieving a User object from a Couchbase bucket.

```javascript
/*
 * user::123 -
 * {
 *   "username": "testUser",
 *   "email": "test@user.com",
 *   "type": "user",
 * }
 */

cushion.get('user::123', function(err, user) {
    if (err) {
        console.log('failed', err);
        return;
    }

    console.log('success!', user);
});
```

### <a href="CouchCushion#cc_getModel" name="cc_getModel">#</a> CouchCushion.**getModel**(*model*)

Used to get a Model class.

**Parameters**:

* *model* {string|Model} - Returns a Model. If the argument given is a string
  the Model that is stored for that string is returned. If the argument given is
  already a Model it returns the copy of it that is stored, if there is one.

**Examples**:

Creating a new User object:
```javascript
var User = cushion.getModel('User');

var newUser = new User();
newUser.username = "newGuy45";
```


### <a href="CouchCushion#cc_getOption" name="cc_getOption">#</a> CouchCushion.**getOption**(*option*)

Used to get the value that is set for an option.

**Parameters**:
* *option* {string} - The name of the option to return.

### <a href="CouchCushion#cc_install" name="cc_install">#</a> CouchCushion.**install**(*installer*[,*options*])

Used to install either a plugin or an adapter, both of which can affect the
base CouchCushion object in a number of ways by adding different methods or
properties.

**Parameters**:

* *installer* {\*} - An installer for the plugin or adapter, usually returned by
  the `require` call.
* *options* {\*} - Options for the adapter/plugin that is being installed.
  Sometimes optional, the exact options allowed depend on the adapter.

**Examples**:

Installing the Couchbase Adapter:
```javascript
var adapter = require('cushion-adapter-couchbase');

cushion.install(adapter, {
    skipProperties: true    // don't add any extra properties to the
                            // CouchCushion object
});
```


### <a href="CouchCushion#cc_model" name="cc_model">#</a> CouchCushion.**model**(*name*[, *schema*[, *override*]])

Used to either get or set a model. In *most* cases can be used as an alternative
to `.getModel`. Whenever a model is created with this method it is then stored,
by name, so that it can be used again later.

**Parameters**:

* *name* {string} - The name of the model to either set or get.
* *schema* {Object|Schema} - The schema to set. If a schema is supplied a new
  model will be created. By default models can't be overritten or edited.
* *override* {Boolean} - If truthy it allows an already existent Model to be
  overwritten.

**Exmaples**:

Creating a new User model:
```javascript
var User = cushion.model('User', {
    // Don't want the type of a model to change, also note that the stored type
    // can be lowercase. This field can be used by the get function to discern
    // the type of an object.
    type: { field: 'constant', value: 'user' },
    username: String,
    email: String,
});

var user = new User();
```

Getting an already created model:
```javascript
var User = cushion.model('User');

var otherUser = new User();
```

### <a href="CouchCushion#cc_save" name="cc_save">#</a> CouchCushion.**save**(*docs*, *cb*[. *db*])

Used to save a document through the an adapter. Like the get function, this will
only have any affect if an adapter to a database is actually installed and setup
correctly.

**Parameters**:

* *docs* {Model|Array<Model>} - The documents to be saved.
* *cb* {function(err)} - A callback to be ran when all documents are saved.
* *db* (opt) - Which adapter to use for getting data. This defaults to the
  adapter that is currently installed, if there is one.

**Examples**:

Getting and then saving a user:
```javascript
/*
 * user::123 -
 * {
 *   "username": "testUser",
 *   "email": "test@user.com",
 *   "type": "user",
 * }
 */

cushion.get('user::123', function(err, user) {
    if (err) return console.log('failed', err);

    console.log('got user:', user);

    user.email = 'user@test.com';

    cushion.save(user, function(err) {
        if (err) return console.log('failed saving user', err);

        console.log('saved user:', user);
    });
});

```

Creating a new user and then saving it:
```javascript
// Set the `name` which will be used as the key when saving the object.
var test = new User({ name: 'user::jdoe');
test.username = 'jdoe';
test.email = 'jdoe@gmail.com';

cushion.save(test, function(err) {
    if (err) throw err;

    cushion.get('user::jdoe', function(err, obj) {
        if (err) throw err;

        console.log(obj.username); // => 'jdoe'
    });
});
```



### <a href="CouchCushion#cc_setOption" name="cc_setOption">#</a> CouchCushion.**setOption**(*option*,*value*)

Used to set the value for an option.

**Parameters**:
* *option* {string} - The name of the option to set.
* *option* {string} - The value to set.