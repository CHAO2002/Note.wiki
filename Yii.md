# Note

* The similar concept of **service** in Spring can be set in the **components** in Yii.
* Components need to be registered before using it in other controllers.

## PHP
* the end of PHP ?> can be omitted in PHP file.
* `define([name], [value]);` Works OUTSIDE of a class definition.
* `const [name]=[value];` Works INSIDE of a class definition, don't need to use`#` before name; use this const with `self::[name]`.
* some common functions need to be imported before using, for example: `use Datetime;` or `use Exception;`.

## EOF
* The usage of EOF need to remove all indent of contents or it will cause "BAD REQUEST" in request.
* The end of EOF need to be alone a line.

