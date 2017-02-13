### Summary

Ember Data comes with an extremely flexible serializer, but its out-of-the-box configuration has some peculiarities:

* An attribute is always serialized, whether or not it's "dirty."
    * You can override this behavior on a per-attribute basis by setting `serialize: false` in the `attrs` property of the serializer for the type, in which case it's never serialized.
* A hasOne relationship is always serialized, whether or not it's "dirty."
    * You can override this behavior on a per-hasOne-relationship basis by setting `serialize: false` in the `attrs` property of the serializer for the type, in which case it's never serialized.

Conversely:

* A hasMany relationship is never serialized (it expects you to update the hasOne side of the relationship instead).
    * You can override this behavior on a per-hasMany-relationship basis by setting `serialize: true` in the `attrs` property of the serializer for the type, in which case it's always serialized, whether or not it's "dirty."

Also, despite the coevolution of Ember Data and the {json:api} specification, it surprisingly doesn't take advantage of many of the different endpoints and request verbs to perform smaller, more atomic operations (e.g. updating a many-to-one association). 

This out-of-the-box behavior is problematic for Sinja applications for several reasons:

1. Several action helpers are only—if ever—used through side-loading (e.g. `graft`), potentially leading to an abundance of dead/unreachable code
1. There is no way to distinguish between an instruction that should be silently dropped and one that should raise an access violation (without comparing the current and requested record states)
1. Request payloads can end up being rather large for complex objects

There's not much we can do about the first point, and any solution for the second point will hopefully address the third point as well. Focusing on the second point, then, consider a situation where an object being saved contains some attributes that the current user does not have permission to update. We don't want to prohibit serialization of these attributes in Ember because *other* users may have the required access. 

What we *really* want is for Ember Data to automatically serialize dirty attributes and relationships in the request payload, and exclude everything else. Fortunately, a great new Ember Addon, ember-data-change-tracker was released recently that allows us to achieve exactly what we want!

### HOWTO

#### Ember

You may need to fine-tune the configuration for your use case, especially if you have multiple adapters and/or backends, or models with thousands of related resources, but in the simplest case:

1. Follow the [ember-data-change-tracker](https://github.com/danielspaniel/ember-data-change-tracker) README to install the addon
    1. Set `trackHasMany` and `auto` to `true` 
    1. Add the `keepOnlyChanged` mixin to your application serializer
1. Enable the `ds-check-should-serialize-relationships` feature flag (i.e. set it to `true`)
1. Add this method to your application serializer:

    ```javascript
    shouldSerializeHasMany({ record }, key, _relationship) {
      return this._canSerialize(key) && this.keepValue(record, key);
    }
    ```

    Add `/* jshint unused:vars */` to the top of the file to ignore the JSHint warning, or `/* eslint no-unused-vars: ["error", { "argsIgnorePattern": "^_" }] */` to ignore the ESLint warning (or just remove the `_relationship` argument from the function definition).