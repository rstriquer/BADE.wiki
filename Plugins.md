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


Some other samples:
1) 'plugin':{'name':'inputmask', 'params':['integer']}
2) 'plugin': {'name': 'inputmask', 'params': ["(99) 9999-9999", "(99) 999.999.999"]}
3) 'plugin': {'name': 'inputmask', 'params': ['99.999-999']}


The only BADE param aside name is the 'params' option which is an array of one of thow parameters, thos parameters are used to pass directly to the imputmask plugin function itself.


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

## updown

Its a proprietary input field plugin aggregated to the BADE project

Bellow visual sample of how it would be shown:<br />
![Visual Sample of the "updown" plugin](https://user-images.githubusercontent.com/669705/44759339-fa7aa180-ab0f-11e8-84e7-aac86f32a582.png)

To activate add the code bellow to your field definition 

```javascript
'plugin':{
  'name': 'updown', 
  'options': {
    'min': '0',
    'max':'255',
    'cicle': true
  }
}
```

The parameters are as shown:

* **min**: the minimum acceptable value;
* **max**: the maximum acceptable value;
* **cycle**: defines if the field should go to max whenever the field is on min value and the down button is clicked or the other way around.
