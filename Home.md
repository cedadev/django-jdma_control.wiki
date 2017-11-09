# JDMA version thinking

### V1 - Basic functionality for testing

Allows users to bundle up a directory (flat directory with no nesting?) as a batch and write it to tape and subsequently retrieve the entire batch of files.

Filenames will include the full directory path.

This version will allow each such batch to have a label and some key,value pairs of metadata.

It will ensure that one of the objects that is stored will be the manifest itself (even though that will be duplicated in the database). 
 - Does the manifest format need definition?
 - Who is responsible for checksums, the app, or the backend, or should it be optionally the app otherwise the backend?

It will have the first version of a backend abstraction suitable for using both tape and an object store as the backend. Some developer testing of the object store backend will have taken place, but the deployed version will not actually write to, or read from, an object store.

The client will be able to:
 - write batches
 - List all batches for a given user.
 - List all files in a given batch.
 - Search all batches for a given file.
 - search for all batches with a given key,value pair (possibly this should be in V1.1)
 - retrieve batches

#### Future Versions

Will be able to
- read and write to an object store via an S3 API, and configure the S3 end-point appropriately. 
     - does this mean create a bucket, or use a bucket that exists already?
- handle nested directories in a sensible way, allowing retrieval of sub-directories only, with or without children. 
- include a client that can walk the batches and potentially identify a set of files for a one batch retrieval from multiple batches.
- request batches to be migrated between tape and object store and vice-versa as well as to/from disk.

A future app may wrap around this one to provide more sophisticated metadata handling, possibly include reading and writing information to a NOSQL database associated with the batches.

 
 




