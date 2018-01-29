Sometimes you want to do a little bit more than just reading the file in as-is.

SmarterCSV 2.x has new built-in mechanisms to do transformations and validations.

![Transmofrifier](https://vignette.wikia.nocookie.net/candh/images/4/43/Amazing_cardboard.png/revision/latest?cb=20060403112906)

## When and What? CSV File Processing Sequence

When SmarterCSV processes a CSV file, it first does these two steps:

* Header Transformations, option:  `:header_transformations`
* Header Validations, option:  `:header_validations`

Either of these are implemented as Ruby Procs, and besides the pre-defined Procs you can create your own customer Procs.

## Pre-Defined Header Transformations

### :keys_as_symbols

This is the default behavior, as explained in The Basics.

### :keys_as_strings

Similar, but strings. Also explained in The Basics.

### :key_mapping

Maps keys from -> to, and can map headers to `nil`, so they can be omitted from the result hashes.

### :none

to disable any default settings, so you can start from a clean-slate.



