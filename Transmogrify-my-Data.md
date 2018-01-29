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
otherwise the Procs you defined will be applied after what is defined in the defaults.


## When and What? CSV File Processing Sequence

When SmarterCSV processes a CSV file, it first does these two steps:

1. Header Transformations, option:  `:header_transformations`
2. Header Validations, option:  `:header_validations`

Either of these are implemented as Ruby Procs, and besides the pre-defined Procs you can create your own customer Procs.

**Please note that `:header_validations` typically throw a validation error.**
They are meant to help you bail-out if you determine an incorrect CSV file was uploaded to your application.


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

### Custom Procs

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


***

![](http://babysatrevenge.weebly.com/uploads/1/0/7/5/10755689/3043677.gif?387)