### Summary

One of the "peculiarities" of Ember Data is that when you save an object, it will serialize all of its attributes and relationships in the request payload, regardless of the "dirtiness" of those attributes and relationships. You can selectively mark attributes so that they are "read-only" (by customizing the serializer for that type and setting `serialize: false` for the property in `attrs`), but there is no good, standard way of serializing only dirty attributes and relationships. And despite the coevolution of Ember Data and the {json:api} specification, it surprisingly doesn't take advantage of many of the different endpoints and request verbs to perform smaller, more atomic operations (e.g. updating a many-to-one association). This is problematic for Sinja applications for several reasons:

1. Several action helpers are only—if ever—used through side-loading (e.g. `graft`), potentially leading to an abundance of dead/unreachable code
1. There is no way to distinguish between an instruction that should be silently dropped and one that should raise an access violation without comparing current and future states
1. Request payloads can end up being rather large

There's not much we can do about the first point, and a solution for the second point will hopefully address the third point as well. Focusing on the second point, then, consider a situation where an object being saved contains some attributes that the current user does not have permission to update. We don't want to prohibit serialization of these attributes because other users might have the necessary permission. 


### HOWTO

#### Sinja

#### Ember

### Notes

### Credit