### Summary

The default [DS.JSONAPISerializer](http://emberjs.com/api/data/classes/DS.JSONAPISerializer.html) class that comes with [Ember Data](https://github.com/emberjs/data) works great out of the box with Sinja and [JSONAPI::Serializers](https://github.com/fotinakis/jsonapi-serializers). However, it performs a lot of costly, unnecessary work in order to normalize already-mostly-normalized {json:api} responses. If your Ember application primarily talks to Sinja, and your Sinja application primarily talks to Ember, you may be able to bypass the normalizeResponse hook in your application-wide DS.JSONAPISerializer entirely and greatly speed things up.

### HOWTO

#### Sinja

1. Add these methods to your base serializer to camelCase attribute and relationship names and singularize types while preserving the default link generation behavior:

    ```ruby
    alias_method :type_for_link, :type

    def type
      object.class.name.demodulize.underscore.dasherize
    end

    alias_method :format_name_for_link, :format_name

    def format_name(attribute_name)
      attribute_name.to_s.camelize(:lower)
    end

    def self_link
      "#{base_url}/#{type_for_link}/#{id}"
    end

    def relationship_self_link(attribute_name)
      "#{self_link}/relationships/#{format_name_for_link(attribute_name)}"
    end

    def relationship_related_link(attribute_name)
      "#{self_link}/#{format_name_for_link(attribute_name)}"
    end
    ```

#### Ember

1. Generate an application-wide serializer (if one doesn't already exist):

    ```sh
    $ ember generate serializer application
    ```

1. Add this method to the generated serializer:

    ```javascript
    normalizeResponse(_store, _primaryModelClass, payload, _id, _requestType) {
      return payload;
    }
    ```

    (Add `/* jshint unused:vars */` to the top of the file to ignore the JSHint warning.)

### Notes

You can still, of course, customize the JSONAPI::Serializers in your Sinja application and the individual DS.JSONAPISerializer classes in your Ember application if you need to do anything gnarly. This just sets a high-performing default for the "happy path." 

### Credit

Hat tip to [Chris Thoburn](https://github.com/runspired) for [sharing](http://emberweekend.com/episodes/run-ember-data-canary) this awesome performance tip on [Ember Weekend](http://emberweekend.com)!