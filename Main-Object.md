# Main Object

The Main Object is how we call the info you pass to the CreateDataTableLite Method which used to configure everything in the plugin.

For a better understanding of the project please visit the [Projct Wiki in github](https://github.com/rstriquer/BADE/wiki).

## Properties

### title_new

A forms title line to use whenever its an add action

### title_old

A form's title line to use whenever its an update action

### table_id

The table's id to bind the form to

### can_edit

Defines if user can edit the line or only see it

### fields

Fields configurations

#### label

Label of the form field to show to the user

#### title

title of the table column

#### placeholder

Input form placeholder, used for input and text fields only
* Ignored when using mask parameter or in a 'img' field type
* All ' (tilde) used in the string will be converted to " (double quotes) whenever building the form.

#### default

default value fot input field
* if its a 'ck' (checkbox) field type them it shoud be  true (as in selected) or false (as in not selected) or even not be created, which is the same as false.

#### value

When updating we use this field. Its more of an intern field

#### maxlength

Similar to the same HTML property, it limits the size of the string in an input type field.

#### type

This property was created to separate "img" field from the others. As time pass BADE evolved into a more complex code, when we sought to use HTML5 we chosse as well to keep some BADE types, therefor "type" controls the BADE field type and we could say the "html_type" controls the sub-type of the "i" BADE field type.

form field type, should be 
* i) Input;
* t) textfield;
* ck) Checkbox;
* s) Select field;
* r) Radio button;

Its also possible to specify an html specific type using the html_type attribute described bellow.

#### html_type

Can be any html5 specific type (color, date, datetime-local, email, month, number, range, search, tel, time, url, week) and its used only with the "i" type

See "type" property above to a better understand of why html_type specific was created.

#### plugin

Plugin parameters to pass to

For a better understanding of the plugins please visit the [Plugins Project Wiki in GitHub](https://github.com/rstriquer/BADE/wiki/Plugins).

##### name

Tells the BADE which plugin to use in the field. Obrigatoty if to use any plugin 
* fastselect) Tells to use fastselect - https://dbrekalo.github.io/fastselect/
* inputmask) Tells to use inputmask - https://github.com/RobinHerbots/jquery.inputmask/

##### options

plugin or field configurations, if necessary.

Obrigatoty whenever using fastselect or inputmask plugin

##### params

Tells BADE which parameters to pass to the used plugin. Obrigatory whenever using inputmask plugin.

#### icon

Field icon object. Ignored in "select" field type. As the project is to use withing bootstrap it only accepcts [Font Awsome](https://fontawesome.com/icons) icon type.

##### image

The image class name

##### orientation

Field icon location (left or right, default left, deve conter apenas 'l' ou 'r' para representar a orientação)

#### button

Action button to use, ignored in "select" input type fields.

##### image

The image class name to use in the button

##### label

Label to use in the button

##### orientation

Field icon location (left or right, default left, deve conter apenas 'l' ou 'r' para representar a orientação)

##### trigger

Receaves a triggered function through the icon click action

#### options

If the field is a SELECT input type whenever field is multiple options leave them here

When using CHECKBOX input type (type="ck") "options" is used to translate the "on"/"off" state to whatever you feel like.

Sample for "ck" field type
```javascript
'options': [{'on': 'Sim', 'off': 'Não'}]
```

Sample for "i" field type
```javascript
'options': [
   {'label': 'Please Select on Option', 'value': '', 'default': true},
   {'label': 'First Name', 'value':'FN'},
   {'label': 'Middle Name', 'value':'MN'},
   {'label': 'Last Name', 'value':'LN'},
]
```

##### label

Label to use in the option

##### value

The value parameter of the option in the select field

##### default 

Defines if the option should be selected whenever adding a new line

if value is empty and the field is required the system will generate an error if that empty option is selected whenever the form is submited.

#### render

Render function to call whenever it is necessary

```javascript
'render': function (val) {return val=='on'?'For Sure!':'Dunno';}
```
#### validation

validation function to call whenever submiting update or add form. It can make use of the javascript confirm or alert function to interact to the user, but it must allways return true or false.

#### comment

Help inline text to show right bellow of the field

#### required

Contains a text message to show the user whenever the field is not rightly filled.

If its empty it indicates the field is not required.

If the field is required BADE will show the text to the user if the field is left empty when the validation function is not defined or whenever the validation function return false otherwyse.

## Sample

Bellow a simple reference to easy the day-to-day use.

```javascript
var users = {
  'title_new': 'Adding a New Line', 
  'title_old': 'Updating an existent line!',
  'table_id': 'dt_emails',
  'can_edit': false,
  'fields': [
    {
      'label': 'Name of the user',
      'title': 'Name',
      'placeholder': null,
      'default': null,
      'value': null,
      'type': 's',
      'plugin': {
        'name':'fastselect',
        'options': {
          'data-user-option-allowed': 'true',
          'data-url': '/ws/v1/getData',
          'data-load-once':'true',
          'data-initial-value': null,
      	},
      	'params': [["(99) 9999-9999", "(99) 999.999.999"]]
      }
      'icon': {
        'image': 'fa-envelope',
        'orientation': null,
      },
      'button': {
        'image': null,
        'label': null,
        'orientation': null,
        'trigger': null,
      },
      'options': [
        {'label': 'Selecione', 'value': '', 'default': true},
        {'label': 'Particular Email', 'value':'Particular'},
        {'label':'Comercial Email', 'value':'Comercial'}
      ],
      'render': null,
      'validation': null,
      'comment': null,
      'required': 'Você deve indicar o tipo do email!'
    }, {
      'label': 'Autorizo a divulgar este email', 'title': 'Publicado', 'type': 'ck',
      'default': false,
      'render': function (f) {return f.prop('checked')?'yes':'no';}
    },
    {'label': 'Descrtion', 'title': 'Descrtion', 'type': 'i'},
    {'label': 'Aleatoryt Observations', 'title': 'Obs', 'placeholder': 'You can leave some extra info in this field if you will', 'type': 'i'},
    {'label': 'Email Account', 'title': 'Email', 'icon': {'image': 'fa-envelope'}, 'type': 'i', 'required': 'You must provide an email',}
  ]
};
```