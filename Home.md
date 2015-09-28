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

Dead simple !! --use the <tabby-tab></tabby-tab> directive and place in any of the div(s) you prefer. I have slapped some bootstrap classes on to it to spice it up
``` html
<div class=" col-md-8 col-md-offset-2"> 
     <tabby-tab></tabby-tab>
</div>
```

### Adding content-tabs
Lastly , boom add some div(s) and you are ready to go!
``` html
<tabby-tab>
<div class='tabby-tab-content' tabby-title='Settings and Configuration'>
<p>TAB NUMBER 1 : Lorem ipsum dolor sit amet, consectetur adipisicing elit. Quisquam, a, recusandae ea velit aliquid voluptatibus dolorum deleniti dolores sapiente delectus veniam praesentium quae modi. Vitae.
</p>
</div>
<div class='tabby-tab-content' tabby-title='Administration'>
<p>TAB NUMBER 2 : Lorem ipsum dolor sit amet, consectetur adipisicing elit. Fugit voluptatum iure illum repudiandae vero quia at impedit aliquid similique est.
</p>
</div>
<div class='tabby-tab-content' tabby-title='Miscelleneous'>
<p>TAB NUMBER 3 : Lorem ipsum dolor sit amet, consectetur adipisicing elit. Saepe, molestias.
</p>
</div>
<div class='tabby-tab-content' tabby-title='Developer'>
<p>TAB NUMBER 4 : Lorem ipsum dolor sit amet, consectetur adipisicing elit. Tempore nesciunt voluptatibus voluptatum eum assumenda. Repudiandae, est, laudantium, beatae, velit voluptatum dicta soluta quaerat nostrum blanditiis similique id possimus.
</p>
</div>
</tabby-tab>
```
Notice how any content for each of the tab content is in a 'div', all what you need to do make it a tab content pane is 
* mark the 'div' with class='tabby-tab-content' :exclamation: failing to do so would leave out that div from the tabby entirely.
* to get the appropriate button titles for each of the panes slap "tabby-title='some title here'" attribute on the same 'div'. The value of the attribute here then goes on to become the title on the button.

### Securing the tabs
``` html
 <div class="row">
        <div class=" col-md-8 col-md-offset-2">
            <tabby-tab user-access="0">
                <br>
                <div class='tabby-tab-content' tabby-title='Settings and Configuration' tabby-access="0">
                    <p>
                        TAB NUMBER 1 : Lorem ipsum dolor sit amet, consectetur adipisicing elit. Quisquam, a, recusandae ea velit aliquid voluptatibus dolorum deleniti dolores sapiente delectus veniam praesentium quae modi. Vitae.
                    </p>
                </div>
                <div class='tabby-tab-content' tabby-title='Administration' tabby-access="0">
                    <p>
                        TAB NUMBER 2 : Lorem ipsum dolor sit amet, consectetur adipisicing elit. Fugit voluptatum iure illum repudiandae vero quia at impedit aliquid similique est.
                    </p>
                </div>
                <div class='tabby-tab-content' tabby-title='Miscelleneous' tabby-access="0">
                    <p>
                        TAB NUMBER 3 : Lorem ipsum dolor sit amet, consectetur adipisicing elit. Saepe, molestias.
                    </p>
                </div>
                <div class='tabby-tab-content' tabby-title='Developer' tabby-access="1">
                    <p>
                        TAB NUMBER 4 : Lorem ipsum dolor sit amet, consectetur adipisicing elit. Tempore nesciunt voluptatibus voluptatum eum assumenda. Repudiandae, est, laudantium, beatae, velit voluptatum dicta soluta quaerat nostrum blanditiis similique id possimus.
                    </p>
                </div>
            </tabby-tab>
```

Notice 
1. tabby-tab element has user-access attribute, this can be pulled from the parent controller. Sets the user access level as an integer 
2. each tabby-tab-content now as another attribute 'tabby-access', which determines which tab content would be shown

All the tab contents that have lesser or equal tabby-access values (compared to user access) would be shown , rest of the tab contents would not be constructed at all. 