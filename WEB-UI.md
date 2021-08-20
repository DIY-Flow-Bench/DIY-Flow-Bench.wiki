The WebUI is a pre-compiled and compressed file that is copied to the ESP32 on initial installation (index.html.gz). The file is a minified and concatenated version of the HTML + CSS + JS files that can be found in the src/ folder. The minification removes all whitespace and comments and joins the files together to produce a single monolithic file. This file is then compressed using GZip to make the index.html.gz file.

Compressing the file in this manner produces a file that is just 5kb in size compared to 35kb. This is a great benefit when using the ESP32 platform, as filespace is limited to just 4mb. The more free space available, the more room we have to store datalogs.

## NodeJS and gulp

To minify and compress the files the NodeJS package 'gulp' is used. It utilises the following dependencies:

- gulp
- gulp-cssnano 
- gulp-terser
- gulp-htmlmin
- gulp-replace
- gulp-gzip
- gulp-remove-html-comments
- gulp-clean

Installation of NodeJS and Gulp is outside of the scope of our support but is well covered on the interwebs. It should be noted that these packages along with their versions are detailed within the package.json file included within the repository...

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

All packages have been installed and tested under node v16.7.0 / gulp 4.0.2 and are the specific versions that the provided gulpfile.js has been tested under. If you use the versions detailed herein, gulp should work as outlined. 

Gulp can also be made to work under other versions should you prefer, just as third party tools can also be used to minify and compress the Web-UI source files. As long as the result is valid html/css/js it should work.

## Gulp build tasks

The gulpfile.js is included in the repository. This contains the gulp build tasks. The default gulp build task will minify the CSS and Javascript, insert it within the HTML file and strip out all comments. It then minifies the resultant HTML code and compresses it before cleaning the build folder. The result is outputted to the data/ folder as index.html.gz. All operations use the build/ folder as a temporary filespace.

```
gulp.task('default', gulp.series('css', 'js', 'html', 'compress', 'clean'))
```

The following additional individual gulp actions are also available

- 'css' - minifies src/style.css and places result in build/style.css
- 'js' - minifies src/javascript.js and places result in build/javascript.js
- 'html' - minifies src/index.html inserts build/style.css and build/javascript.js and places result in build/index.html
- 'compress' - compresses build/index.html and places result in data/index.html.gz
- 'clean' - deletes content of the build/ folder

To call the relevant gulp task you should issue the following commands

```
gulp css
gulp js
gulp html
gulp compress
gulp clean
```

Or to run the default task simply...

```
gulp
```

## Native file support

It should also be noted that the native uncombined and unminified HTML/CSS/JS files will also work if copied directly to the ESP32 via SPIFFS file transfer. The drawback here is obviously the file space impact that this has, but it does provide those not comfortable with using NodeJS and gulp a method by which they can edit and test modifications to the Web-UI