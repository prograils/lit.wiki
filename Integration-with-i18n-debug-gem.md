To use together with the https://github.com/fphilipe/i18n-debug, simply do this in an initializer:

``` ruby
I18n.backend.class.prepend(I18n::Debug::Hook)
```