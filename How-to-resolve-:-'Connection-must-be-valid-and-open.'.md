Here is the complete error : System.InvalidOperationException : 'Connection must be valid and open.'

If you encounter this error while using a ExecuteNonQuery on a MySqlCommand object you might be wondering why (that's actually a common reflex isn't it?).

Here's how you should write your code :

First take your [connection Object](https://github.com/Kayoshi-dev/ProjetChargeon/wiki/How-to-get-the-connection-object) and Open the connection by doing so :
`connection.Open();`

then you can Execute the ExecuteNonQuery method.

and now you should close the connection by doing so :

`connection.Close();`

To sum up : 	
			
`connection.Open();`

`req.ExecuteNonQuery();`

`connection.Close();`
