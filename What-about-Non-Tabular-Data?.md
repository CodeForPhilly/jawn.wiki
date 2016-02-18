### Question: 
> Is there work underway to do this same thing for other non-binary data serializations? Tabular data is great for a lot of stuff that I'd stuff in a dataframe, but I'd also be interested in the same for textual data, json, xml, and even well-defined binary (or binary-ish) data representations (think Pickle or the emerging Parquet / Arrow work from Apache)...

> Or is the thinking that all of these can boil down to tabular / columnar data if you take the time to apply RDBMs strategies?

### Answer:
Between jawn and the main dat project, we've got you covered. 

While jawn is focused on tabular data, the [main dat project](http://github.com/maxogden/dat) is focused on version control for arbitrary directories of files. It uses [hyperdrive](http://github.com/mafintosh/hyperdrive) to do that.  **You can put any type of file, including tabular data, into hyperdrive.** The advantage of putting your tabular data jawn is that it will track row-by-row changes -- the vocabulary of changes will match the kind of changes that happen in your data. Internally, jawn and hyperdrive are like siblings. They are two different ways to break your data into 'blocks' and write them int into [hypercore](http://github.com/mafintosh/hypercore).  This means there are many opportunities to combine functionality and track heterogeneous datasets together. Down the road, we might be able to make dat do this transparently, but for now we're treating tabular data as its own specialized case.

In the case of more **structured data in formats like XML, JSON and RDF**, if you want "object-level" or "row-level" change tracking.  The best approach would be to break those data down into related tables of rows & columns - as you say, take the time to boil them down to tabular/columnar data and apply strategies reminiscent of an RDBMS.  To support this, the dat beta allowed you to have multiple 'datasets' (aka. tables) in a single dat repository.  Jawn will support this too (see [Issue #14](https://github.com/CfABrigadePhiladelphia/jawn/issues/14)).

Note, however, that unlike a SQL database, you would not need to worry about things like denormalizing data. Also, unlike a triplestore, dat/jawn is not aware of the relationships between content. It does not have a notion of a 'foreign key' -- that is entirely up to you. We are just providing a stable way to track changes to the data over time and to sync those changes across participating hosts.

With textual data, there might be advantages to using git rather than dat, since version control of text files is the main thing git was created for. Alternatively, someone could write a dat module that tracks text files line-by-line like git rather than doing hyperdrive's default of tracking changes in ~20kb chunks.