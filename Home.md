### Inclusions and references
Make sure you have all these in place in the html head references
``` html
<head>
    <title></title>
    <script src="Scripts/jquery-1.9.0.js"></script>
    <script src="Scripts/bootstrap.js"></script>
    <script src="Scripts/angular.js"></script>
    <script src="Scripts/angular-route.js"></script>
    <link href="Content/bootstrap.css" rel="stylesheet" />
    <link href="Content/bootstrap-theme.css" rel="stylesheet" />
    <link href="Content/custom.css" rel="stylesheet" />
    <script src="ng/modules/myApp.js"></script>
    <script src="ng/controllers/mainController.js"></script>
    <script src="ng/directives/tabbyTab.js"></script>
    <script src="ng/directives/contentInject.js"></script>
    <script src="ng/directives/blurOnHit.js"></script>
</head>
```
### Directive's manifestation

Dead simple- use the <tabby-tab></tabby-tab> directive and place in any of the div(s) you prefer. I have slapped some bootstrap classes on to it to spice it up
``` html
<div class=" col-md-8 col-md-offset-2"> 
     <tabby-tab></tabby-tab>
</div>
```