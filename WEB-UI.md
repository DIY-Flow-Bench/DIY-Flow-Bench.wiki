The WebUI is a pre-compiled and compressed file that is copied to the ESP32 on initial installation (index.html.gz). The file is a minified and concatenated version of the HTML + CSS + JS files that can be found in the src/ folder. The minification removes all whitespace and comments and joins the files together to produce a single monolithic file. This file is then compressed using GZip to make the index.html.gz file.

Compressing the file in this manner produces a file that is just 5kb in size compared to 35kb. This is a great benefit when using the ESP32 platform, as filespace is limited to just 4mb. The more free space available, the more room we have to store datalogs.

## Compiling / compressing the Web UI

The raw web UI files can be found in the /ESP32/DIY-Flow-Bench/src folder. They can actually be used in their raw format but will obviously take up more room in their uncompressed format. This means that you can edit and use the raw files if you wanted. The best option however is to compress the files, this is achieved by using a package called Gulp

## NodeJS and gulp

To minify and compress the files the NodeJS package 'gulp' is used. [Gulp](https://github.com/gulpjs/gulp) is a command line tool that helps automate workflow tasks. It supports a variety of tasks that can all be packaged up to run as a single automated process.

The environment required for DIY-Flow-Bench requires that gulp is installed with the following dependencies:

- gulp
- gulp-cssnano 
- gulp-terser
- gulp-htmlmin
- gulp-replace
- gulp-gzip
- gulp-remove-html-comments
- gulp-clean

Installation of NodeJS and Gulp is outside of the scope of our support but is well covered on the interwebs. 

NOTE: If you develop using VSCode then there are several extensions that can be used to run Gulp tasks

We have included gulpfile.js / package.json / package-lock.json / platformio.ini within the repository to give you a head start on getting your environment set up but advise that you use the most current stable versions of those packages to avoid any potential vulnerabilities..

Gulp can also be made to work under other versions should you prefer, just as other third party tools can also be used to minify and compress the Web-UI source files. As long as the result is valid html/css/js it should work.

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

To call the relevant gulp task you should issue the following commands in your terminal or VSCode extension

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

This method can be useful for testing or for those where using gulp or minifying the files by another method is not achievable.