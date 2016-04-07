<p align="center"><img src="http://freehtml5.co/wp-content/uploads/2015/10/booster_featured_img.png" width="500"/></p>

##Design
The internet has come a long way in the way it presents web pages. From plain text pages to high-resolution photographs and animations, the success of each website relies on its user experience. And the user experience in turn relies on good, clean design. FreeHTML5.co offers simple templates that allowed us to hit the ground running in terms of getting our splash page up and running with minimal fuss. We chose Booster specifically for it clean navigation bar, color palette, and organization. 

###Bootstrap

<p align="center"><img src="http://thesiteslinger.com/wp-content/uploads/2013/08/Twitter-Bootstrap-Logo.jpg" width="200" align="middle" /></p>

The Booster template itself relies on the Bootstrap design framework created by Twitter. [Bootstrap](http://getbootstrap.com/) allows this template to display well on mobile platforms such as tablets and cellphones. The navigation bar appears different on desktop than it does on mobile, for example. Bootstrap has the capability of restructuring the web page based on the detected screen resolution.  

<p align="center"><img src="https://github.com/richeyh/cs373-idb/blob/dev/app/static/images/Screenshot_2016-03-23-15-10-12.png" width="400" /></p>

##Embedded Media
Our choice of embedded media comes in the form of each book's cover art and author's profile image. The addition of the author's image helps to bring the author to life, make them more than just a name on a page, but a real person. Although there's the saying "Don't judge a book by its cover," we all do. Many people have fond memories of trips to their local library with their families or at school. Many people have go down the aisles of a library and pick out books based on not only their descriptions, but also on their cover art. To enhance the user experience on our pages, we provide for the user the ability to view the cover of the books.

For the second iteration of our project used the NYTimes Bestsellers API and MechanicalSoup to make it possible to have these images on both pages finding the image urls. We used this same method to make the book's description and author's biography available on their respective pages. For more information, see [Data Scraping: Amazon](https://github.com/richeyh/cs373-idb/wiki/Design#amazon).

##Images
In addition to the embedded media we utilize stock photos throughout, particularly on our splash page. The splash page contains the first images our users see when they visit our site, so we chose images that were not only of high-quality, but relevant and eye catching. Throughout the course of this project, we discovered many sources of amazing stock photos available for use at no cost. 
* [Stock Up](http://www.sitebuilderreport.com/stock-up)
* [Pexels](https://www.pexels.com/)
* [Gratisography](http://gratisography.com/)
* [Death to the Stock Photo](http://deathtothestockphoto.com/)

##AngularJS
<p align="center"><img src="https://angularjs.org/img/AngularJS-large.png" width="500" align="middle" /></p>

[AngularJS](https://angularjs.org/) is " what HTML would have been, had it been designed for building web-apps". AngularJS adapts and extends traditional HTML to present dynamic content through data-binding that allows for the automatic synchronization of models and views. This way, AngularJS de-emphasizes explicit Document Object Model (DOM) manipulation. In this project, we have used AngularJS to present data through an Angular table that sorts and paginates. The data is dynamic and links to detail pages about each entry in the table. AngularJS utilizes **ng-directives** which defines an AngularJS application and binds application data to the HTML view. These directives are in the form of HTML attributes.  Below is an example code for what an AngularJS application looks like:
```html
<!DOCTYPE html>
<html>
<script src="http://ajax.googleapis.com/ajax/libs/angularjs/1.4.8/angular.min.js"></script>
<body>
<div ng-app="">
        <p>{{hello}}</p>
</div>
</body>
</html>
```
```javascript
var app = angular.module('myApp', []);
app.controller('appCtrl', function($scope){
	$scope.hello = "Hello World!"
});
```
In the code above, `{{hello}}` binds to `$scope.hello` and `"Hello World!"` will be displayed through HTML.