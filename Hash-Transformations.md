Hash Transformations are your bread & butter.

They are applied to each row of the CSV file, after SmarterCSV makes a hash out of it.

Hash transformations come in handy when you want to convert data for some of the rows into a different format, e.g. you can turn numerical data in strings into Ruby numbers, or dates in strings into Ruby dates.

### :strip_spaces


Here you can find the code for the pre-defined [hash transformations](https://github.com/tilo/smarter_csv/blob/2.0-develop/lib/smarter_csv/hash_transformations.rb)