Sometimes you want to do a little bit more than just reading the file in as-is.

SmarterCSV 2.x has new built-in mechanisms to do transformations and validations.

![Transmofrifier](https://vignette.wikia.nocookie.net/candh/images/4/43/Amazing_cardboard.png/revision/latest?cb=20060403112906)


## Transformations / Validations

Both transformations and validations are defined as an array of Procs.
e.g.

```
header_transformations: [ :none, :keys_as_strings ]
```

This way you can define the sequence in which the Procs are applied.

The special symbol `:none` allows you to start from `[]` without any pre-existing default settings, 
otherwise the Procs you defined will be appended after the defaults.


## How a CSV File is processed

When SmarterCSV processes a CSV file, it will run a sequence of transformations and validations.

Either of these 5 transformations/validations are implemented as Ruby Procs, and besides the pre-defined Procs you can create your own customer Procs.


### For the header in the CSV File:

1. Header Transformations, option:  `:header_transformations`
2. Header Validations, option:  `:header_validations`, typically raise an exception

**Please note that `:header_validations` typically throw a validation error.**
They are meant to help you bail-out if you determine an incorrect CSV file was uploaded to your application.

If you specify `:user_provided_headers`, then the two steps above are not processed.

### For each row of the CSV File:

1. Data Transformations, option: `:data_transformations`, for general transformations

2. Hash Transformations, option: `:hash_transformations`, when you want to transform specific fields
3. Hash Validations, option: `:hash_validations`, log errors and warnings

The option `:remove_empty_hashes` is evaluated after step 3, and if set to true, it will remove any data hashes which would be empty. Default setting is true.


## Pre-Defined Header Transformations


### :none

to disable any pre-existing default settings, so you can start from a clean-slate.

### :keys_as_symbols

This is the default behavior, as explained in [The Basics](https://github.com/tilo/smarter_csv/wiki/The-Basics).

### :keys_as_strings

Similar, but strings. Also explained in [The Basics](https://github.com/tilo/smarter_csv/wiki/The-Basics).

Don't forget to start with `:none`.

### :key_mapping

With `:key_mapping` you can completely or partially re-map your header keys. 

Maps keys from -> to, and can map headers to `nil`, so they can be omitted from the result hashes.

The [`key_mapping_spec.rb`](https://github.com/tilo/smarter_csv/blob/2.0-develop/spec/smarter_csv/key_mapping_spec.rb) has some examples on how to use this.

## Custom Header Transformations via Procs

You can always define your own custom Procs.

```
camelcase_headers = Proc.new {|headers|
  headers.map{|x| x.strip.downcase.gsub(/(\s|\-)+/,'_').split('_').map(&:capitalize).join }
}

options = {
  header_transformations: [:none, camelcase_headers ]
}
data = SmarterCSV.process('/tmp/test.csv', options)
 => [{"Category"=>"Red", "FirstName"=>"John", "Age"=>"35"}]
```

## Pre-defined Header Validations

The main reason for `:header_validations` is for you to be able to abort processing the CSV file if the headers are not correct. e.g. if someone uploads an incorrect file to your application.

### :unique_headers

You probably don't want to disable this validation.

It checks what the column headers of your CSV file look after transformation, and throws `SmarterCSV::DuplicateHeaders` if there are duplicates.

```
employee_id,email,first_name,last_name,email,department
```

Which of the columns labeled `email` would you like to use for the values in your data hashes?
For an application this is a no-go, and that's why an exception is thrown.

Note: If you manually process such a file, the `:user_provided_headers` option comes in handy.

### :required_headers

Let's say someone uploads this kind of CSV file:

```
employee_id,email,first_name,last_name,department
```

But you really need the `manager_email` column for your application.

```
options = { 
  header_validations: [ required_headers: [:email,:manager_email] ]
}
```

If a CSV file does not contain both of these headers after transformation, the validation will throw `SmarterCSV::MissingHeaders`.

The [`invalid_headers_spec.rb`](https://github.com/tilo/smarter_csv/blob/2.0-develop/spec/smarter_csv/invalid_headers_spec.rb) has some examples on how to use this.

As with the header_transformations, you can also define custom header_validations through Procs.

***

![](http://babysatrevenge.weebly.com/uploads/1/0/7/5/10755689/3043677.gif?387)