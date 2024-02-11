### How to reduce HTTP requests and speed up a website
### 0. Audit webapp performance
### 0.1 Choose a reliable hosting provider
### 1.1. Use Content Distribution Network CDN (exp. jQuery cdn link) and leverage browser caching
### 1.2. Browser Local Storage Object
### 2.1. Optimize and combine resources (images, css, js)
### 2.2. Compress your images and iframe your videos (user youtube or wistia, instead original video) (tinypng https://tinypng.com/ )
linux comand> sips -Z 300 image.png
### 2.3. Combine images in one file(button images or background), combine very used js files  in one js file, combine very used css file in one css file
### 3.1. Implement the lazy loading technique
### 3.2. Image loading lazy or smaller version comes first and bigger after.
### 3.3. use URI instead of small pictures (data URI Generator) + GZIP
### 4.1. Unload unnecessary resources from pages
### 4.2. Use your fonts the smart way (reduce font amount)
### 4.3. Remove Dependencies (such as jQuery or Bootsrap if not used)
### 5. Set your website to load JavaScript files asynchronously
### 6.1. Minify your code (compiler or UglifyJS)
### 6.2. Minimizing the number of external scripts
### 7. Gzip your files - compresing the file
### 8. Optimaze Render Blockin Resources
### 9. Using Static Pages if possible
### 10. Rewrite your site
<br/>
*https://pagespeed.web.dev/analysis/
*chrome dev tools lighthouse