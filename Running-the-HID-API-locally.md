# In construction

You will need to apply the following patch if you want to run HID locally via docker.

    diff --git a/config/web.js b/config/web.js
    index e54bf88..6dddee7 100644
    --- a/config/web.js
    +++ b/config/web.js
    @@ -254,6 +254,9 @@ module.exports = {
           security: {
             xframe: true
           }
    +    },
    +    state: {
    +      isSecure: false
         }
       }
 };
