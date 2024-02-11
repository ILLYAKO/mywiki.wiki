How to reduce HTTP requests and speed up a website
0. Audit webapp performance1.<br/>
0.1 Choose a reliable hosting provider<br/>
1.1. Use Content Distribution Network CDN (exp. jQuery cdn link) and leverage browser caching<br/>
1.2. Browser Local Storage Object<br/>
2.1. Optimize and combine resources (images, CSS, js)<br/>
2.2. Compress your images and iframe your videos (user youtube or wistia, instead original video) (tinypng https://tinypng.com/)<br/>
Linux comand> sips -Z 300 image.png<br/>
2.3. Combine images in one file(button images or background), combine very used js files  in one js file, combine very used CSS file in one CSS file<br/>
3.1. Implement the lazy loading technique<br/>
3.2. Image loading lazy or smaller version comes first and bigger after.<br/>
3.3. use URI instead of small pictures (data URI Generator) + GZIP<br/>
4.1. Unload unnecessary resources from pages<br/>
4.2. Use your fonts the smart way (reduce font amount)<br/>
4.3. Remove Dependencies (such as jQuery or Bootstrap if not used)<br/>
5. Set your website to load JavaScript files asynchronously<br/>
6.1. Minify your code (compiler or UglifyJS)<br/>
6.2. Minimizing the number of external scripts<br/>
7. Gzip your files - compressing the file<br/>
8. Optimize Render Blocking Resources<br/>
9. Using Static Pages if possible<br/>
10. Rewrite your site<br/>
<br/>
*https://pagespeed.web.dev/analysis/<br/>
*chrome dev tools lighthouse<br/>