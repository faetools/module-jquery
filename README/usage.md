Import the module in the configuration of the site or module:

```yaml
module:
  imports:
    - path: github.com/faetools/module-jquery
```

jQuery goes into the bundle of [module-js-bundler](https://github.com/faetools/module-js-bundler), so each page needs `{{ partial "footer/js" . }}` at its end.

The bundle holds the scripts in the order of their paths, and jQuery is `js/jquery-3.7.0.js`. A script that uses it must come later in the alphabet, such as `assets/js/toggle.js` or `assets/js/jquery-menu.js`.
