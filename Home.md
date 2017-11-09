# JDMA version thinking

### V1 - Basic functionality for testing

Allows users to bundle up a directory as a batch and write it to tape and subsequently retrieve the entire batch of files.  This directory may have subdirectories but have no nesting - i.e. there is no recorded relationship between the files, directory and subdirectories beyond that which is encoded in the file path.

Filenames will include the full directory path.

This version will allow each such batch to have a label and some key, value pairs of metadata, using a dictionary rather than taggit module (probably).

It will ensure that one of the objects that is stored will be the manifest itself (even though that will be duplicated in the database). 
 - Proposed manifest format could closely match that of the underlying models:
```
    Migration
        user
        workspace
        external_id
        label
        registered_date
        original_path
        unix_user_id
        unix_group_id
        unix_permission
    MigrationFiles
        path, digest (checksum)
        path, digest
        ...
        path, digest
``` 
or it could exploit an extension to an external manifest format.   
 - The app is responsible for checksums.  They are first calculated when the files are migrated (PUT) to the external storage.  They are calculated again in the VERIFY stage to be compared with the initial checksums. _Where and how is server parallelism defined? This could be very expensive_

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
       Current thinking is that a bucket will be created for each workspace.  It will be created if it doesn't already exist, or added to if it already does. _Could a user maintain their own inventory outside of the server, and use AWS?_ Answering this question might introduce yet another abstraction, to the persistence layer ...

- handle nested directories in a sensible way, allowing retrieval of sub-directories only, with or without children. 
- include a client that can walk the batches and potentially identify a set of files for a one batch retrieval from multiple batches.
- request batches to be migrated between tape and object store and vice-versa as well as to/from disk.

A future app may wrap around this one to provide more sophisticated metadata handling, possibly include reading and writing information to a NOSQL database associated with the batches.

 
 




