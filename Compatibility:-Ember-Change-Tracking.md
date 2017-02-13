### Summary

Ember Data comes with an extremely flexible serializer, but its default configuration has some peculiarities:

* An attribute is always serialized, whether or not it's "dirty."
    * You can override this behavior on a per-attribute basis by setting `serialize: false` in the `attrs` property of the serializer for the type, in which case it's never serialized.
* A belongsTo or hasMany/many-to-many relationship is always serialized, whether or not it's "dirty."
    * You can override this behavior on a per-relationship basis by setting `serialize: false` in the `attrs` property of the serializer for the type, in which case it's never serialized.

Conversely:

* A hasMany/one-to-many relationship is never serialized (it expects you to update the belongsTo side of the relationship instead).
    * You can override this behavior on a per-relationship basis by setting `serialize: true` in the `attrs` property of the serializer for the type, in which case it's always serialized, whether or not it's "dirty."

Also, despite the coevolution of Ember Data and the {json:api} specification, it surprisingly doesn't take advantage of many of the different endpoints and request verbs to perform smaller, more atomic operations (e.g. updating a many-to-one association). 

This out-of-the-box behavior is problematic for Sinja applications for several reasons:

1. Several action helpers are only—if ever—used through side-loading, potentially leading to an abundance of dead/unreachable code
1. There is no easy way to distinguish between the parts of the request object that should be treated as user-driven instructions (e.g. "I want to update this field"), and the parts that are always included due to the serializer configuration
1. Request payloads can end up being rather large for complex objects with many relationships

There's not much we can do about the first point, and any solution for the second point will hopefully address the third point as well. Focusing on this, then, what we *really* want is for Ember Data to automatically serialize dirty attributes and relationships in the request payload, and exclude everything else. The request object will then only contain user-driven instructions and we can apply Sinja's role-based authorization scheme to determine whether or not the corresponding operations are permitted. 

Fortunately, a great new Ember Addon was released recently that allows us to track changes to attributes and relationships, and we can use this knowledge to customize the serializer to do exactly what's described above! 

### HOWTO

#### Ember

You may need to fine-tune the configuration for your use case, especially if you have multiple adapters and/or backends, or models with thousands of related resources, but in the simplest case:

1. Follow the [ember-data-change-tracker](https://github.com/danielspaniel/ember-data-change-tracker) README to install the addon
    1. Set `trackHasMany` and `auto` to `true` 
    1. Add the very simple `keepOnlyChanged` [mixin](https://github.com/danielspaniel/ember-data-change-tracker/blob/master/addon/mixins/keep-only-changed.js) to your application serializer
1. Enable the `ds-check-should-serialize-relationships` feature flag (i.e. set it to `true`)
1. Add this method to your application serializer:

    ```javascript
    shouldSerializeHasMany({ record }, key, _relationship) {
      return this._canSerialize(key) && this.keepValue(record, key);
    }
    ```

    Add `/* jshint unused:vars */` to the top of the file to ignore the JSHint warning, or `/* eslint no-unused-vars: ["error", { "argsIgnorePattern": "^_" }] */` to ignore the ESLint warning (or just remove the `_relationship` argument from the function definition).

### Notes

You may still set `serialize: false` in the `attrs` property of the serializer for the type to prevent an attribute or relationship from ever being serialized.

If you are using or want to use [DS.EmbeddedRecordsMixin](http://emberjs.com/api/data/classes/DS.EmbeddedRecordsMixin.html) with Sinja, please reach out to me on the EmberJS Community Slack to discuss your use case.