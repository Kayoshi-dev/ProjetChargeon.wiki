It's pretty simple, all you have to do is to add a new line after you have binded the data source to your combo box.

For example : 

`cb_titreAssAtt.DataSource = listePendingAssistance.Tables[0];`

`cb_titreAssAtt.SelectedItem = null;`

and that's all! 