## [CouchCushion](CouchCushion)

**Methods**

* [CouchCushion.connect](CouchCushion#cc_connect) - a proxy to access the installed adapter's connect function.
* [CouchCushion.get](CouchCushion#cc_get) - get a document via the installed adapter
* [CouchCushion.getModel](CouchCushion#cc_getModel) - get a model from the model list.
* [CouchCushion.getOption](CouchCushion#cc_getOption) - get the value of an option.
* [CouchCushion.install](CouchCushion#cc_install) - load an adapter or plugin for use.
* [CouchCushion.model](CouchCushion#cc_model) - create or return a model.
* [CouchCushion.save](CouchCushion#cc_save) - save documents to the installed adapter.
* [CouchCushion.setOption](CouchCushion#cc_setOption) - set the value of an option.

## [Model](Model)

**Methods**

* [Model](Model#_model) - construct the model.
* [Model.set](Model#_set) - set all of the model's field data.
* [Model.primeData](Model#_primeData) - alias for `Model.set`.
* [Model.save](Model#_save) - save the doc.
* [Model.getValue](Model#_getValue) - get a simple value representative of the model and its data.

**Properties**

* [Model.options](Model#_options) - the options that are set to the model.
* [Model._id](Model#_id) - readonly, the value that will be used as the key when saving to a database adapter.

## [Field](Field)

**Methods**

* [Field](Field#_field) - construct the field with given options.
* [Field.get](Field#_get) - get the value of the field.
* [Field.set](Field#_set) - set the value of the field.
* [Field.allowOptions](Field#_allowOptions) - allow options to be set on the field when constructing.

**Properties**

* [Field.options](Field#_options) - The different options that are set for the field.

## [Schema](Schema)

* [Schema](Schema#m_schema) - construct the schema.
* [Schema.compute](Schema#m_compute) - add a computed property.
* [Schema.method](Schema#m_method) - add a schema method.

**Properties**

* [Schema.schema](Schema#p_schema) - object representation of the base schema.
* [Schema.computed](Schema#p_computed) - computed properties for the schema.
* [Schema.methods](Schema#p_methods) - schema methods.