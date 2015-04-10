> [Wiki](home) ▸ [Api Reference](API-Reference) ▸ **Model**

Models are the main objects used to represent data, and they all inherit from
the base Model class. Once instantiated, models can be different from each
other, but each will have some of the same base properties and methods presented
here.

### <a href="Model#_model" name="_model">#</a> **Model**(*options*)

New models generally have to be constructed to be used, and the base Model
object will rarely be used by itself.

When constructing the name parameter can be supplied, and that will be used as
the model's key when communicating with the adapter/db.

**Parameters**:

* *options* {object} - Options supplied to the model.

**Examples**:

Creating and constructing a new User model:
```javascript
// Instead of instantiating a Model object directly, we let Couch Cushion take
// care of parsing the schema and creating a varation of the Model class to
// suite our needs.
cushion.model('User', {
    username: String,
    email: String,
});

// We've created it, now retrieve it
var UserModel = cushion.model('User');

// Construct a new user with a key to use as the name.
var newUser = new User({ name: 'usr::1' });
```


### <a href="Model#_getValue" name="_getValue">#</a> Model.**getValue**([*getAll*, [*asJson*, [*withComputed*, [*withMethods*]]]])

Returns a value that is representative of the entire of the entire model. This
method is used for generating the value that is stored by the adapter, and is
useful for getting a value to be represented as Json.

Some models might have a recursive structure that cannot be easily represented
in json, this function can help serve as a remedy for that problem.

**Parameters**:

* *getAll* {Boolean} - Whether or not to traverse through all sub-models and
  fields when getting the value. This should be rarely needed.
* *asJson* {Boolean} - Whether or not to return a JSON string instead of a plain
  Javascript object.
* *withComputed* {Boolean} - To include computed properties in the result.
* *withMethods* {Boolean} - To include schema methods with the result.

**Examples**:

Returning a user as a json response with express:
```javascript
var cushion = require('couch-cushion'),
    User = cushion.model('User');

app.use('/', function(req, res, next) {

    var user = new User();

    user.username = 'john_doe';
    user.email = 'jdoe@email.com';

    res.json(user.getValue());
});
```

### <a href="Model#_set" name="_set">#</a> Model.**set**(*data*, *cb*)
### <a href="Model#_primeData" name="_primeData">#</a> Model.**primeData**(*data*, *cb*)

Both are the same function. They set the values of the fields on the model to
that from a set of data.

**Parameters**:

* *data* {Object} - An object with keys and values to be set on the model.
* *cb* {function(key, data[key]} - A callback that is ran for each field that is
  set. No real discerned use for this at the moment.

**Examples**:

Setting a user model with an object:
```javascript
var user = new User();
user.set({
    username: 'jdoe',
    email:    'test@gmail.com'
});
```


### <a href="Model#_save" name="_save">#</a> Model.**save**(*cb*[, *db*])

Saves the model to a supplied adapter. This is usually used by the CouchCushion
object to save the document, as the adapter isn't always included as part of a
newly constructed model.

**Parameters**:

* *cb* {function(err, res)} - A callback function that is supplied an error, if
  there is one, and the response back from the adapter.
* *db* (opt) {Adapter} - The adapter to save to.

**Examples**:

Saving a newly created user object:

```javascript
var user = new User();
user.set({
    username: 'jdoe',
    email:    'test@gmail.com'
});

user.save(function(err, res) {
    if (err) throw err;

    console.log('success: ', res);
});

```