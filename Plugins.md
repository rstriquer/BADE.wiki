# Plugins

Plugins are complementary jQuery objects to the BADE project

## inputmask
Project Page: https://github.com/RobinHerbots/jquery.inputmask/

This plugin in meant to be used with "input" type fields (type attribute in the Main JSON Object like 'i');

There are two ways of use inputmask as a plugin, one is a simpler way in which you only pass one parameter to the plugin function, the plugin object in the main JSON would look like bellow

```javascript
{'name': 'inputmask', 'params':['999']}
```
it only pass the "999" mask to the inputmask plugin as if you would be calling $('#field').inputmask('999'); yourself. But f you should use a more complex mask you can make use of the seccond parameter to the inputmask plugin as shown bellow:

```javascript
{'name': 'inputmask', 
  'params':[
    'decimal',
    {  
      'alias': 'currency',
      'digits': 2,
      'digitsOptional': false,
      'autoGroup': true,
      'allowMinus': false,
      'prefix': 'R$ ',
      'radixPoint': ',',
      'groupSeparator': '.',
      'placeholder': 'R$ 0,00',
      'rightAlign': true,
      'autoUnmask': true
    }
  ]
}
```

This way would be like if you wore calling $('#field').inputmask('decimal', obj_var); yourself.

## fastselect
Project Page: https://dbrekalo.github.io/fastselect/

This plugin in meant to be used with "select" type fields (type attribute in the Main JSON Object like 's');

You pass all the parameters in the 'options' attribute as shown ..

```javascript
{'options': {
          'data-user-option-allowed': 'true',
          'data-url': '/ws/v1/getData',
          'data-load-once':'true',
          'data-initial-value': null,
          value="new data,separator"
          data-initial-value='[{"text": "Please, select one option", "value" : ""}, {"text": "A tree", "value" : "1"}, {"text": "An apple", "value" : "2"}]'
	}}
```