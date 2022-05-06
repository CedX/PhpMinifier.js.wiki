[Gulp](https://gulpjs.com) plug-in minifying [PHP](https://www.php.net) source code by removing comments and whitespace.

## Quick start
Install the latest version of **Gulp-PHP-Minify** with [npm](https://www.npmjs.com) package manager:

``` shell
npm install @cedx/gulp-php-minify
```

For detailed instructions, see the [installation guide](Installation).

## Usage
If you haven't used [Gulp](https://gulpjs.com) before, be sure to check out the [related documentation](https://gulpjs.com/docs/en/getting-started/quick-start), as it explains how to create a `gulpfile.js`, as well as install and use plug-ins.
Once you're familiar with that process, you may install the plug-in.

> **Caution:** this plug-in uses the syntax of [ECMAScript modules](https://nodejs.org/api/esm.html) exclusively. It will not work in a `gulpfile.js` file based on [CommonJS modules](https://nodejs.org/api/modules.html).

### Programming interface
The plug-in takes a list of [PHP](https://www.php.net) scripts as input, and removes the comments and whitespace in these files by applying the [`php_strip_whitespace()`](https://www.php.net/manual/en/function.php-strip-whitespace.php) function on their contents:

```js
import gulp from "gulp";
import phpMinify from "@cedx/gulp-php-minify";

export function compressPhp() {
  return gulp.src("path/to/**/*.php", {read: false})
    .pipe(phpMinify())
    .pipe(gulp.dest("path/to/out"));
}
```

> **Caution:** the plug-in only needs the file paths, so you should specify the `read` option to `false` when providing the file list, and you should not have any other plug-in before it.

## See also
- [API reference](https://cedx.github.io/gulp-php-minify)
- [npm package](https://www.npmjs.com/package/@cedx/gulp-php-minify)
- [Code coverage](https://app.codecov.io/gh/cedx/gulp-php-minify)