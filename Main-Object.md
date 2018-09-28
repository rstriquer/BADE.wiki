The Main Object is how we call the info you pass to the CreateDataTableLite Method which used to configure everything in the plugin.

For a better understanding of the project please visit the [Projct Wiki in github](https://github.com/rstriquer/BADE/wiki).

# Properties

## title_new

A forms title line to use whenever its an add action

## title_old

A form's title line to use whenever its an update action

## table_id

The table's id to bind the form to

## can_edit

Defines if user can edit the line or only see it

## fields

Fields configurations.

For more details about fields atribute see  [Main Object Fields Attribute](https://github.com/rstriquer/BADE/wiki/Main-Object-Fields-Attribute).


# Sample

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