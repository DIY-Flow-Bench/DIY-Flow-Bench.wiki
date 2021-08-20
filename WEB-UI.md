The WebUI is a pre-compiled and compressed file that is copied to the ESP32 on initial installation. The file is a minified and concatenated version of the HTML + CSS + JS files that can be found in the src/ folder. The minification removes all whitespace and comments and joins the files together to produce a single monolithic file. This file is then compressed using GZip to make the index.html.gz file.

Compressing the file in this manner produces a file that is just 5kb in size compared to 35kb.

To minify and compress the files the NodeJS package 'Gulp' is used. It utilises the following dependencies:

- gulp
- gulp-cssnano 
- gulp-terser
- gulp-htmlmin
- gulp-replace
- gulp-gzip
- gulp-remove-html-comments
- gulp-clean

These packages along with their versions are detailed within the package.json file included within the repository

```
  "dependencies": {
    "gulp-clean": "^0.4.0",
    "gulp-cli": "^1.4.0",
    "gulp-cssnano": "^1.1.0",
    "gulp-gzip": "^1.4.2",
    "gulp-htmlmin": "^5.0.1",
    "gulp-remove-html-comments": "^1.0.1",
    "gulp-replace": "^1.1.3",
    "gulp-terser": "^2.0.1"
  },
  "devDependencies": {
    "gulp": "^4.0.2"
  }
```

All packages are installed under node v16.7.0

The default Gulp build task will minify the CSS and Javascript, insert it within the HTML file and strip out all comments. It then minifies the resultant HTML code and compresses it before cleaning the build folder.

```
gulp.task('default', gulp.series('css', 'js', 'html', 'compress', 'clean'))
```

All operations are carried out in the build folder, with the resultant index.html.gz file written to the data folder.