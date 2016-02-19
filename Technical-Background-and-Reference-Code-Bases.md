## Technical Goals

Ultimately we hope to integrate with [dat](https://github.com/maxogden/dat). There are a few different ways that could happen. For now, we're just focusing on implementing our key features.

The key features for jawn are to:
  * **manage and track change history** in tabular data
  * **create historical checkpoints** with metadata (e.g., message, timestamp, author)

Jawn relies on [hypercore](https://github.com/mafintosh/hypercore) to handle the core functions around creating merkle chains. 

  * **supply access points to data** across the network with a peer-to-peer model
  * **sync incrementally** between machines

This is where jawn connects with the current work of the dat team, who created hypercore and are using it to do the same things with directories of files. For more technical info about hypercore, see the [Hypercore Spec](https://github.com/mafintosh/hyperdrive/blob/master/SPECIFICATION.md)

## Background

In early 2015 the [dat team](http://dat-data.com) released a beta version of dat that included most of the functionality that we want to include in the first release of jawn. That dat beta allowed you to import tabular data, which is rows & columns like you find in CSV (Comma Separated Values) or TSV (Tab Separated Values) files. 

The key features for Dat beta were to:
  * **manage and track change history** in binary and tabular data
  * **supply access points to data** across the network with a peer-to-peer model
  * **create historical checkpoints** with metadata (e.g., message, timestamp, author)
  * **sync incrementally** between machines

In late 2015, based on their experience with the beta release, the dat team pivoted their efforts to focus initially on easy _file_ distribution rather than emphasizing tabular data. For more info about this decision, watch the video of the [talk @karissa gave on Designing Dat 1.0 for ROpenSci Community Call](https://vimeo.com/147914258)

[![Video: Designing Dat 1.0 for ROpenSci Community Call](
https://i.vimeocdn.com/video/546715050_200x150.webp)](https://vimeo.com/147914258)

If you want detailed information about our initial design discussions for jawn and how it connects with hypercore and the current work of the dat team, there is a [video of the intial design discussion](https://youtu.be/vvC0RTnm-iU) and [detailed notes from that call](https://docs.google.com/document/d/1NBgLnqyI6Fv1q1c6u-hQH0LWB2_qn0nC8ZoZ8Et-iUI/edit?usp=sharing).

# Reference Code Bases

In late 2015, the dat team rebooted their code base, setting aside [dat-core](https://github.com/maxogden/dat-core). Instead of building on dat-core, they created [hypercore](https://github.com/mafintosh/hypercore) and [hyperdrive](https://github.com/mafintosh/hyperdrive).  For our purposes, that old code from early 2015 is a useful reference.

* [clone of the 2015 dat beta](https://github.com/flyingzumwalt/dat-2015-beta)
* [dat-core](https://github.com/maxogden/dat-core), which was used by the dat beta
* The current version of [dat](https://github.com/maxogden/dat)
* The current version of [hypercore](https://github.com/mafintosh/hypercore)
* The current version of [hyperdrive](https://github.com/mafintosh/hyperdrive)