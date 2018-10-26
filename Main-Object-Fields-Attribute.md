Its an object containing Table Row definitions to define how BADE will work on each field both in the Editor Form and the DataTable object.

# 1. label

Label of the form field to show to the user

# 2. title

title of the table column

# 3. placeholder

Input form placeholder, used for input and text fields only
* Ignored when using mask parameter or in a 'img' field type
* All ' (tilde) used in the string will be converted to " (double quotes) whenever building the form.

# 4. default

default value fot input field
* if its a 'ck' (checkbox) field type them it shoud be  true (as in selected) or false (as in not selected) or even not be created, which is the same as false.

# 5. value

When updating we use this field. Its more of an intern field

# 6. maxlength

Similar to the same HTML property, it limits the size of the string in an input type field.

# 7. type

This property was created to separate "img" field from the others. As time pass BADE evolved into a more complex code, when we sought to use HTML5 we chosse as well to keep some BADE types, therefor "type" controls the BADE field type and we could say the "html_type" controls the sub-type of the "i" BADE field type.

form field type, should be 
* i) Input;
* t) textfield;
* ck) Checkbox;
* s) Select field;
* r) Radio button;

Its also possible to specify an html specific type using the html_type attribute described bellow.

# 8. html_type

Can be any html5 specific type (color, date, datetime-local, email, month, number, range, search, tel, time, url, week) and its used only with the "i" type

See "type" property above to a better understand of why html_type specific was created.

# 9. img

Whenever the img type of the field is used this object should be set to specify image output attribute.

The BADE plugin will use of local data processing power to deliver to the server an image as specified in this object.

## 9.1. width

The width size of the output image in numeric values. Default: "1024"

## 9.2. height

The height size of the output image in numeric values. Default: "1024"

## 9.3. type

The mime type of the file in a string. Default: "image/jpeg";

## 9.4. quality

If the mime type allows this numeric parameter will be used to specify the output image quality. Default: "0.9"

"1" means 100% quality

# 10. plugin

Plugin parameters to pass to

For a better understanding of the plugins please visit the [Plugins Project Wiki in GitHub](https://github.com/rstriquer/BADE/wiki/Plugins).

## 10.1. name

Tells the BADE which plugin to use in the field. Obrigatoty if to use any plugin 
* fastselect) Tells to use fastselect - https://dbrekalo.github.io/fastselect/
* inputmask) Tells to use inputmask - https://github.com/RobinHerbots/jquery.inputmask/

## 10.2. options

plugin or field configurations, if necessary.

Obrigatoty whenever using fastselect or inputmask plugin

## 10.3. params

Tells BADE which parameters to pass to the used plugin. Obrigatory whenever using inputmask plugin.

# 11. icon

Field icon object. Ignored in "select" field type. As the project is to use withing bootstrap it only accepcts [Font Awsome](https://fontawesome.com/icons) icon type.

## 11.1. image

The image class name

## 11.2. orientation

Field icon location (left or right, default left, deve conter apenas 'l' ou 'r' para representar a orientação)

# 12. button

Action button to use, ignored in "select" input type fields.

## 12.1. image

The image class name to use in the button

## 12.2. label

Label to use in the button

## 12.3. orientation

Field icon location (left or right, default left, deve conter apenas 'l' ou 'r' para representar a orientação)

## 12.4. trigger

Receaves a triggered function through the icon click action

# 13. options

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

## 13.1. label

Label to use in the option

## 13.2. value

The value parameter of the option in the select field

## 13.4. default 

Defines if the option should be selected whenever adding a new line

if value is empty and the field is required the system will generate an error if that empty option is selected whenever the form is submited.

# 14. render

Render function to call whenever it is necessary

```javascript
'render': function (val) {return val=='on'?'For Sure!':'Dunno';}
```
## 14.1. validation

validation function to call whenever submiting update or add form. It can make use of the javascript confirm or alert function to interact to the user, but it must allways return true or false.

# 15. comment

Help inline text to show right bellow of the field

# 16. required

Contains a text message to show the user whenever the field is not rightly filled.

If its empty it indicates the field is not required.

If the field is required BADE will show the text to the user if the field is left empty when the validation function is not defined or whenever the validation function return false otherwyse.
