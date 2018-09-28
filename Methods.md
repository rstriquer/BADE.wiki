Methods aggregated in the project

# addEditableRow

calls the [DataTable Add Rows API methos](https://datatables.net/examples/api/add_row.html) but manage to add the action column if user has authority to do so by checking the property can_edit of the Main Object


If the field is edited using fastselect plugin in which you have multiple choices you'd should pass an array as parameter, like in the third item splited in the sample bellow.

## Sample
```JavaScript
ServicesTable.addEditableRow(
  ["", "9", "1,2,3".split(","), "0", "90.00", "45", "1", "", "", "9"]
);
```