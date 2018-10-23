# Watching mode and Hot Module Reload

```bash
$ npm run watch:dev

# for yarn:
$ yarn watch:dev
```

# Using Vue Devtools on your popup

By default, you can't use [Vue Devtools](https://github.com/vuejs/vue-devtools) on your popup page because of [some reason](https://github.com/vuejs/vue-devtools/issues/120). 

[@wujunchuan](https://github.com/wujunchuan) found a solution to make it works anyway.

### Install and run Vue Devtools

Run `npm i -g @vue/devtools`, then run `vue-devtools`.

### Configuring your extension

A new window opens, copy the first `<script>` (it should be something like `<script src="http://localhost:8098"></script>`).

Then update your `src/popup/popup.html` like this:

```diff
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Title</title>
  <link rel="stylesheet" href="popup.css">
+ <% if (NODE_ENV === 'development') { %>
+   <!-- Load Vue Devtools remote ONLY in development -->
+   <script src="http://localhost:8098"></script>
+ <% } %>
</head>
...
```

**Note:** Since [#336](https://github.com/Kocal/vue-web-extension/pull/336), it is now possible to use [EJS](http://ejs.co/) on HTML files. Also it automatically inject all environment variables (from `process.env`).

....

...

...
