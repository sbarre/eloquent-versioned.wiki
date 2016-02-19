# TODO / Roadmap

* Support UUID as primary ID (inspired by [this blog post](http://garrettstjohn.com/article/using-uuids-laravel-eloquent-orm/))
* Add model-property-based minor updating (array of attributes that don't trigger versioning on change/update)
* Investigate using pre/post save hooks to handle versioning instead of extending built-in save() for better compatibility with other traits and custom code