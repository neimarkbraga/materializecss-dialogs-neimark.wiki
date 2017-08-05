# materializecss-dialogs-neimark.js
A js plugin that displays dialog similar to javascript's alert(), confirm(), and prompt().
Dialogs are displayed in form of modal of MaterializeCss, which means this plugin is dependent to MaterialaizeCss.
<br /><br />
download the materializecss-dialogs-neimark.js in (https://github.com/neimarkbraga/materializecss-dialogs-neimark)
<br />
Requirements to run this plugin: 
* MaterializeCss Framework
* jquery


***

## Getting Started
Link the files that are required <br />
```html
<!--jquery-->
<script type="text/javascript" src="https://code.jquery.com/jquery-3.2.1.min.js"></script>

<!--MetrializeCss Links-->
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/materialize/0.100.1/css/materialize.min.css">
<script src="https://cdnjs.cloudflare.com/ajax/libs/materialize/0.100.1/js/materialize.min.js"></script>

<!--the plugin-->
<script type="text/javascript" src="materializecss-dialogs-neimark.min.js"></script>
```

### Initialize
Put an instance to a variable - this variable will be used to call functions from plugin.<br />
```javascript
$(document).ready(function () {
    var myDialog = new MaterializeDialog();
});
```

### Alert Function
Here is an example code to display an alert:<br />
```javascript
$(document).ready(function () {
    var myDialog = new MaterializeDialog();

    myDialog.alert("Hello World", "this is a message to display", function () {
        console.log("alert closed"); //executes when dialog closes
    });       
});
```

### Parameters of alert function
* **title** (*String*) - title for your message
* **message** (*String*) - your message
* **callback** (*Function*) - a callback function when dialog was answered by the user. No parameters since there is no return value.

### Confirm Function
Here is an example code to display a confirm dialog:<br />
```javascript
$(document).ready(function () {
    var myDialog = new MaterializeDialog();

    myDialog.confirm("Confirm", "Do you want to execute your action?", function (err, result) {
        console.log(result); //if the user clicked "No" then the result is false, otherwise true
    });       
});
```

### Parameters of confirm function
* **title** (*String*) - title for your message
* **message** (*String*) - your message
* **callback** (*Function*) - a callback function when the dialog closes. Parameters:
    * **err** (*String*) - this will always be null, i put this just to standardize my code
    * **result** (*Boolean*) - the result of the dialog returns boolean - true for yes, false otherwise

### Prompt Function
Here is an example code to display a confirm dialog:<br />
```javascript
$(document).ready(function () {
    var myDialog = new MaterializeDialog();
    
    var promptOptions = {
        type: 'text', //default is text
        placeholder: 'Your Name', //default is empty string
        value: '', //default is empty string
        required: true //default is false
    };

    myDialog.prompt("Your Name", "What is your name?", function (err, result) {
        console.log(result); //executes after when user submitted his/her answer
    },promptOptions);      
});
```

### Parameters of prompt function
* **title** (*String*) - title for your message
* **message** (*String*) - your message
* **callback** (*Function*) - a callback Function when the answer submitted by the user. Parameters:
    * **err** (*String*) - this will always be null, i put this just to standardize my code
    * **result** (*String*) - the value of user's input
* **options** (*String*) - options to customize the prompt dialog here is a sample options value: 
```javascript
    var myOptions = {
        type: 'number', //type of html input you want to prompt to user. Default: 'text'
        placeholder: 'your number', //the placeholder for the input field. Default: *empty string*
        value: '1234567890', //predefined value of input. Default: *empty string*
        required: true //if true, then the answer cannot be empty:  Default: false
    }
```

### Preloader
Javascript doesn't have this kind of dialog. Preloader is a bottom sheet modal that displays a circular preloader and a label "Loading...". You can use this if you want to inform the user that you're processing something like retrieving data from server. here is an example code of preloader:
```javascript
$(document).ready(function () {
    var myDialog = new MaterializeDialog();
    
    var myPreloader = new myDialog.preloader("Retrieving data from server"); //This line of code will trigger a new preloader to display

    //preloader cannot be closed with user interaction, you have to close it programmatically
    setTimeout(function(){//just to simulate a process
        myPreloader.close(); //close preloader after 5 seconds
    }, 5000);
});
```

### Parameters of preloader
* **label** (*String*) - a message you want to display while processing. Initially the default value is "Loading..."<br />
if label is not specified then the default label will take place.


### Options for plugin
You can customize the dialog modals by specifying options. Example: 
```javascript
$(document).ready(function () {
    var myDialog = new MaterializeDialog({
        color: '#8bc34a', //Color for your preloader and button. default value is *empty string*
        opacity: .5, // Opacity of modal background
        inDuration: 300, // Transition in duration
        outDuration: 200, // Transition out duration
        startingTop: '4%', // Starting top style attribute
        endingTop: '10%', // Ending top style attribute
        dialogTitleTag: 'h4', // The tag name for the dialog's title
        preloaderSize: 'small', // Size of circular preloader
        preloaderLabelTag: 'h5', // Tag Name for the preloader's label
        preloaderDefaultLabel: 'Loading...' // Default label of preloader. takes place if label is not specified at instance
    });
});
```