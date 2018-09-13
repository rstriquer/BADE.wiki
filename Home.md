# Welcome to the BADE wiki!

If you are new to the project pleas read the [README.md](https://github.com/rstriquer/BADE#bade-to-bid-your-data) file in the project files

For more details use the pages menu on the right to navigate in the project wiki pages.

And by the way ... Yes, thank you. I'm very creative! BADE means Bootstrap AdminLTE DataTable Editor! For it was made to use with [AdminLTE](https://adminlte.io/themes/AdminLTE/) interface.

## Instalation

create a directory wherever you wish in your project's structure and use the old and gold ...

```shell
git clone git@github.com:rstriquer/BADE.git .
```

## Initial Configuration

Well its not about configuration, the plugin have no actual configuration,
but bare in mind this is the very first zero version therefor (and as allways)
we had no time to implement translations for any other language but 
Portuguese-Brasil and English-USA, so ... if you are fond of any other language we urge to you
to fork! Go around, make some changes and get back to us about translations
and stuff.

## Dependencies References

Dependencies references are quite useful whenever developing, therefore we list the following projects used:
* [Twitter Bootstrap](http://getbootstrap.com/): http://getbootstrap.com/
* [jQuery from jQuery Foundation](http://jquery.com/): http://jquery.com/
* [SpryMedia DataTables](https://datatables.net/examples/styling/bootstrap.html): https://datatables.net/examples/styling/bootstrap.html
* [dbrekalo fastselect](https://dbrekalo.github.io/fastselect/): https://dbrekalo.github.io/fastselect/
* [RobinHerbots Inputmask](https://robinherbots.github.io/Inputmask/): https://robinherbots.github.io/Inputmask/

## How To Use

To use the plugin in you page you'd have to have ...

... a bootstrap "default_modal" configured as shown (pays attention to 'id's properties of the code which can't be other them the above)

```html
<div class="modal modal-default fade" id="default_modal" style="display: none;"><div class="modal-dialog"><div class="modal-content">
<div class="modal-header">
	<button type="button" class="close" data-dismiss="modal" aria-label="Close">
		<span aria-hidden="true">×</span>
	</button>
	<h4 class="modal-title" id="default_title"></h4>
</div>
<div class="modal-body" id="default_content"></div>
<div class="modal-footer">
	<button type="button" class="btn btn-default pull-left" id="default_modal_close" data-dismiss="modal">Close</button>
	<button type="button" class="btn btn-primary" id="default_modal_salvar" data-loading-text="<i class='fa fa-spinner fa-spin' style='font-size:24px'></i>">Save</button>
</div>
</div></div></div>
```

... a link to load the plugin in the HTML file

```html
<script type="text/javascript" src="/[path to ...]/jquery.BADU.js"></script>
```

... a table (and if you'd like a personalized external "add button" ...)
```html
<button type="button" class="btn btn-default" id="dt_user_add"><i class="fa fa-plus"></i></button> System Users:<br />
<table id="dt_user" class="table table-bordered table-hover"></table>
```

and finely the javascript code creating the Main Object and passing it to the CreateDataTableLite method ...
```javascript
var users = {
	'title_new': 'Add new User to the Table!', 'title_old': 'Editing Users Data!', 'table_id': 'dt_users','fields': [
	{'label': 'Users contact email', 'title': 'Email', 'type': 'i', 'placeholder': 'A valid personal email.', 'required': 'You must provide an email.'},
	{'label': 'User Type', 'title': 'Type', 'type': 's', 'options': [
		{'label': 'Please Select', 'value': '', 'default': true}, {'label': 'Operator', 'value': 'operator'}, {'label': 'Administrator', 'value': 'admin'},
	], 'required': 'You must choose the users type'}
	],
};
jQuery.fn.CreateDataTableLite(users);
```