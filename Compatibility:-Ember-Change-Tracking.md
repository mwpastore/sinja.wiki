### Summary

One of the "peculiarities" of Ember Data is that when you save an object, it will serialize all of its attributes and relationships in the request payload, regardless of the "dirtiness" of those attributes and relationships. You can selectively mark attributes so that they are "read-only" (by customizing the serializer for that type and setting `serialize: false` for the property in `attrs`), but there is no built-in, straightforward way of serializing only dirty attributes and relationships. And despite the coevolution of Ember Data and the {json:api} specification, it surprisingly doesn't take advantage of many of the different endpoints and request verbs to perform smaller, more atomic operations (e.g. updating a many-to-one association). 

This is problematic for Sinja applications for several reasons:

1. Several action helpers are only—if ever—used through side-loading (e.g. `graft`), potentially leading to an abundance of dead/unreachable code
1. There is no way to distinguish between an instruction that should be silently dropped and one that should raise an access violation without comparing current and future states
1. Request payloads can end up being rather large for complex objects with several `hasMany` relationships

There's not much we can do about the first point, and any solution for the second point will hopefully address the third point as well. Focusing on the second point, then, consider a situation where an object being saved contains some attributes that the current user does not have permission to update. We don't want to prohibit serialization of these attributes in Ember because *other* users may have the required access. Instead, when we receive the request on the server, we'll need to compare the value in the payload to the current value in the database and decide how to proceed:

| Role? | Values are the same | Values are different |
| ---- | ------------------- | -------------------- |
| **User has access to update** | Ignore (or lazily update) | Update |
| **User does not have access** | Ignore | Error! |

We can apply the same strategy to relationships (e.g. only raise an error from `graft` if the indicated related resource is different than the current related resource). 

To be clear, this is a completely ridiculous strategy. It would break Sinja's role-based authorization scheme and add a *ton* of complexity to your action helpers. What we *really* want is for Ember Data to not serialize unchanged attributes and relationships in the request payload in the first place. This will let us completely ignore that entire dimension of logic from the above table, and as a convenient side-effect greatly reduce request payload sizes. 

Fortunately, a great new Ember Addon was released recently that allows us to achieve exactly what we want. 

### HOWTO

#### Ember

1. Follow the [ember-data-change-tracker](https://github.com/danielspaniel/ember-data-change-tracker) README to install the addon
1. You may need to fine-tune the configuration for your use case, especially if you have multiple adapters and/or backends, or models with thousands of related resources, but in the simplest case:
    * Set `trackHasMany` to `true`
    * Set `auto` to `true`
    * Add the `keepOnlyChanged` mixin to your application serializer