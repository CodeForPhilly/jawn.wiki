Welcome to the dat-tables wiki!

The main project page is hosted on the [Code for Philly website](https://codeforphilly.org/projects/dat_tables).

## Reference Code Bases

Ultimately we hope to integrate with [dat](https://github.com/maxogden/dat)
Jawn relies on [hypercore](https://github.com/mafintosh/hypercore) to handle the core functions around creating merkle chains. For more technical info about hypercore, see the [Hypercore Spec](https://github.com/mafintosh/hyperdrive/blob/master/SPECIFICATION.md)

In early 2015 the dat team released a beta version of dat that included most of the functionality that we want to include in the first release of jawn. In late 2015, they rebooted their code base, setting aside [dat-core](https://github.com/maxogden/dat-core) building on [hypercore](https://github.com/mafintosh/hypercore) and [hyperdrive](https://github.com/mafintosh/hyperdrive) instead of building on [dat-core](https://github.com/maxogden/dat-core).  For our purposes, that old code from early 2015 is a useful reference.

* [clone of the 2015 dat beta](https://github.com/flyingzumwalt/dat-2015-beta)
* [dat-core](https://github.com/maxogden/dat-core)