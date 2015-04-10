> [Wiki](home) ▸ **Fields**

Couch Cushion includes a handful of primitive field types that can be used when
defining your schema. Most of the basic Javascript types are represented, as
well as a handful of other types that are there to (hopefully) make your life
easier.

Field types, with aliases:

* **bool** - Also: Bool, Boolean, boolean
* **constant** - Also: Constant, Const, const
* **date** - Also: Date, Time, time
* **enum** - Also: Enum, Enumerable, enumerable
* **id** - Also: Id
* **model** - Also: Model
* **number** - Also: Number
* **object** - Also: Object, Array, array
* **string** - Also: String


# Bool

Represents a boolean value (true/false).

**Aliases**: Bool, bool, boolean, Boolean

```javascript
cushion.model('BooleanModel', { bool: Boolean });
```

# Constant

Represents a constant value that cannot be changed after being set for the first
time.

**Aliases**: Constant, constant, const, Const

```javascript
cushion.model('Test', { type: { field: 'constant', value: 'test' }});
```

# Date

Represents a date value. The value returned and stored by this field is
formatted as an ISO 8601 string. In actual use it is a Javascript Date object.

**Aliases**: Date, date, time, Time

```javascript
cushion.model('Clock', { time: Time });
```

# Enum

Represents a value that can only be one of a set number of options.

**Aliases**: Enum, enum, Enumerable, enumerable

**Options**:

* choices - An array of values that the field can be.

```javascript
cushion.model('Test', {
    status: { field: 'enum', choices: ['online', 'offline', 'away']},
});
```

# Id

A field that represents the id of an object. This field is special as it can be
used also for creating a guid key for an object on the fly if a name isn't
supplied as the key. It can hold any string as its value.

**Aliases**: Id, id

**Options**:

* prefix - A prefix that will be used for the id. If supplied the prefix and the
  id itself will be separated by colons, `::`.

**Methods**:

* generate - Generates a guid id with the given prefix and sets the value to it.

```javascript
cushion.model('Test', {
    id: { field: 'id', prefix: 'pfx' },
    // The id field, used on the id property of the schema will be used as the
    // model's key/_id if none other is supplied.
});
```

# Model

Represents another model that can be stored as part of the defined model. The
value that is stored for the model is dependent on the model itself, but
generally it'll be stored as just the key of the model that is used to store it
in the database/adapter.

Model fields, unlike the primitive types, must have its value accessed through
the `_` property on the field.

**Aliases**: Model, model

**Methods**

* **getValue**(*getAll*) - Gets a value representative of the field, much like
  [Model.getValue](Model#_getValue).
* **save** - Saves the value to the db, basically an alias for the save method
  of the represented model.
* **load**(*cb*[, *id*]) - Loads the value as a fully usable model, rather than
  just a string representing its key.

**Properties**

* **`_`** - Allows access to the model itself.

```javascript
var Like = cushion.model('Like', {
    target: Model, // Comment Model
    owner:  Model, // User Model
});

var like = new Like();

like.owner = new User();

// Have to use `_` property to access model directly
like.owner._.username = 'johnDoe';
```

# Number

Represents a numeric value.

**Aliases**: Number, number

```javascript
cushion.model('Numeric', { value: Number });
```

# Object

Represents an object or an array. Both are stored and handled in the same
manner. When the value is defined using `Array` or `array` the default value is,
by default, `[]` instead of a plain object. When the value is defined using
`Object` or `object`, the default value is, by default, `{}`.

Object fields, unlike the primitive types, must have their values accessed
through the `_` property on the field.

**Aliases**: Object, Array, array

**Properties**

* **`_`** - Allows access to the object itself.

```javascript
cushion.model('Test', {
    stats: { field: Object, default: { count: 0, sum: 0 }},
    pages: Array,
});
```


# String

Represents a string value.

**Aliases**: String, string

```javascript
cushion.model('News', { title: String });
```