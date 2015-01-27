## Categories

- [Adapters](#adapter-sync-layer-plugins)
- [Attribute Utilities](#attribute-utilities)
- [Events](#events)
- [Misc](#misc)
- [Security](#security-plugins)

<a name='wiki-adapter-sync-layer-plugins'></a>
## Adapter (Sync Layer) Plugins

- [modella/ajax](/modella/ajax) - RESTful AJAX HTTP adapter.
- [modella/ejdb](/modella/ejdb) - Ejdb database adapter.
- [modella/leveldb](/modella/leveldb) - Leveldb database adapter.
- [modella/mongo](/modella/mongo) - Mongo database adapter.
- [alexmingoia/modella-mysql](/alexmingoia/modella-mysql) - MySQL database adapter.
- [alexmingoia/modella-memory](/alexmingoia/modella-memory) - In memory adapter.
- [staygrimm/modella-pouchdb](/staygrimm/modella-pouchdb) - PouchDB database adapter.
- [lvivier/modella-nedb](/lvivier/modella-nedb) - NeDB database adapter.

<a name='wiki-attribute-utilities'></a>
## Attribute Utilities

- [modella/validators](/modella/validators) - Validations for attributes
- [modella/slug](/modella/slug) - Slug generation on attributes
- [ramitos/modella-level-relations](https://github.com/ramitos/modella-level-relations) - levelup based modella relations
- [deedubs/modella-joi-validator](/deedubs/modella-joi-validator) - Use [hapijs/joi](/hapijs/joi) to validate attributes.

<a name='wiki-events'></a>
## Events

- [modella/change-saved](/modella/change-saved) - `change saved` event for when dirty attrs are persisted.

<a name='wiki-misc'></a>
## Misc.

- [alexmingoia/modella-resource](/alexmingoia/modella-resource) - Expose Modella models via RESTful resource middleware (for use with Express).
- [modella/friendly-errors](/modella/friendly-errors) - add friendly error messages to attributes.
- [modella/save-invalid](/modella/save-invalid) - Save invalid models and mark them as dirty in the database.

<a name='wiki-security-plugins'></a>
## Security Plugins

- [modella/auth](/modella/auth) - Authorization plugin.
- [modella/filter](/modella/filter) - Filter sensitive fields from a JSON blob.
- [modella/protection](/modella/protection) - Mass-assignment protection.
- [modella/bcrypt](/aukan/modella-bcrypt) - Encrypt password using bcrypt.