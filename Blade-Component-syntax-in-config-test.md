This solution was proposed by [@olexoliinyk0](https://github.com/olexoliinyk0) in [#15](https://github.com/kudashevs/laravel-share-buttons/issues/15).

I use [blade-ui-kit/blade-icons](https://github.com/blade-ui-kit/blade-icons) for my custom icons sets, and for social icons I've tried to use them too, but when I tried to put [Blade Component](https://laravel.com/docs/11.x/blade#rendering-components) syntax in the `config/share-buttons.php` within `templates` values - like so 

```php
// config/share-buttons.php
// ... 
'twitter' => '<a href=":url" class="social-button:class":id:title:rel><x-buk-icon name="social-twitter" width="24" height="24"/></a>',
// ...
```
it just rendered nothing - because the whole string itself is not handled as a Blade template. 

To achieve the intended I've done the following: 
```php
// resources/components/social-share-buttons.blade.php
@props([
    'url' => '',
    'title' => '',
    'socials' => [
        'twitter' => [],
    ],
])

@php
    $renderer = ShareButtons::page($url, $title);

    foreach ($socials as $name => $options) {
        if (!is_string($name)) {
            $renderer->{$options}();
        } else {
            $renderer->{$name}($options);
        }
    }

    $rendered = Blade::render($renderer->render());
@endphp

{!! $rendered !!}
```
Then it processed the final string via Blade's `render` and displayed the icon as I've wanted. 

Proposed by [@olexoliinyk0](https://github.com/olexoliinyk0) in [#15](https://github.com/kudashevs/laravel-share-buttons/issues/15).
