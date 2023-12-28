# SmarterCSV 2.x

SmarterCSV 2 is a Ruby Gem for smarter importing of CSV Files as Arrays of Hashes, suitable for parallel processing with Sidekiq or Resque, as well as direct processing of the resulting hashes with Rails, e.g. ActiveRecord or Mongoid.

SmarterCSV 2 is still an experimental pre-release, so if you want to use the stable 1.x version of this gem, please check the [README for the main branch](https://github.com/tilo/smarter_csv#smartercsv).

## Why? 

Ruby's CSV library's API is pretty old, and its processing of CSV-files returning Arrays of Arrays feels 'very close to the metal'. The output is not easy to use - especially not if you want to create database records from it. Another shortcoming is that Ruby's CSV library does not have good support for huge CSV-files, e.g. there is no support for 'chunking' and/or parallel processing of the CSV-content (e.g. with Sidekiq),

As the existing CSV libraries didn't fit my needs, I was writing my own CSV processing - specifically for use in connection with Rails ORMs like ActiveRecord, Mongoid, or MongoMapper. In those ORMs you can easily pass a hash with attribute/value pairs to the create() method. The lower-level Mongo driver and Moped also accept larger arrays of such hashes to create a larger amount of records quickly with just one call.

## Contents
* [Upgrading from SmarterCSV 1.x to 2.x](https://github.com/tilo/smarter_csv/wiki/Upgrading-from-SmarterCSV-1.x-to-2.x)

* [Getting Started](https://github.com/tilo/smarter_csv/wiki/Getting-Started)
* [The Basics](https://github.com/tilo/smarter_csv/wiki/The-Basics)

* [Transmogrify my Data](https://github.com/tilo/smarter_csv/wiki/Transmogrify-my-Data)

* [Header Transformations](https://github.com/tilo/smarter_csv/wiki/Header-Transformations)
* [Header Validations](https://github.com/tilo/smarter_csv/wiki/Header-Validations)
* [Data Transformations](https://github.com/tilo/smarter_csv/wiki/Data-Transformations)
* [Hash Transformations](https://github.com/tilo/smarter_csv/wiki/Hash-Transformations)
* [Hash Validations](https://github.com/tilo/smarter_csv/wiki/Hash-Validations)

* Customize any Transformations or Validations


* Error Handling

* Parallel Processing
