> [Wiki](home) ▸ [Api Reference](API-Reference) ▸ **Field**

Fields are the components that make up models, they can be considered the
individual properties that actually store the data of the model. Fields, even
more so than the base [Model](Model) class, aren't generally worked with
directly. Instead, fields are generally created and set through a model's
[Schema](Schema).

For the most part, the fields on a model are transparent.

There are a number of different pre-set field types, representing a number of
different types that are available in Javascript. Some have more options and
methods than others, but generally they all inherit from the same class and have
some of the same methods available to them.

For an explanation of each of the different fields that are available, see:
**[Fields](Fields)**.

### <a href="Field#_field" name="_field">#</a> Field(*options*)

The constructor for a field, they accept a number of different options depending
on the type of field that it is. For the most part the following option values
are available on each field, however:

* *readonly* {Boolean} - Whether or not the field can be edited again after
  being set.
* *name* {String} - The name that the field will be stored as, i.e. `username`.
* *default* {*} - The default value for the field, when none is supplied.

**Parameters**

* *options* {Object} - An object containing options for constructing the field.

**Examples**:

Constructing a new Field:
```javascript
// Generally fields aren't instantiated directly, instead they are created as a
// result of a model schema

cushion.model('Email', {
    // email becomes the name of the field, and String is the type of field that
    // gets created.
    email: String,

    // username is the name of the field, other options can be set as part of
    // the definition of the field
    name: { field: 'string', readonly: true, default: 'Anon' },
});

```


### <a href="Field#_get" name="_get">#</a> Field.get()

Returns the value that the field represents. This is usually handled
transparently on the model that is being manipulated and doesn't need to be
accessed directly.


### <a href="Field#_set" name="_set">#</a> Field.set(*value*)

Same scenario as `.get`, but for setting the value.


### <a href="Field#_allowOptions" name="_allowOptions">#</a> Field.allowOptions(...)

Allow options to be set as part of the field, this is generally used internally
only.


### <a href="Field#_options" name="_options">#</a> Field.options

The options property, containing the different options that are set on the
field.
