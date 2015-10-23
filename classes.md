# Tentative class definitions
Definition of the classes and what properties they have.

## Documents

+ [*UnprocessedDocument*](classes/unprocessed_document)
    + Document name
    + Raw HTML

+ [*Document*](classes/document)
    + Document name
    + Term occurence map

+ [*DocumentReader*](classes/document_reader)
    + Used for reading file(s) to produce UnprocessedDocument objects

## Queries

+ [*UnprocessedQuery*](classes/unprocessed_query)
    + Query id
    + Raw querystring

+ [*Query*](classes/query)
    + Query id
    + Query terms

+ [*QueryReader*](classes/query_reader)
    + Used for reading query file to produce UnprocessedQuery objects

## Processing

+ [*TermProcessor*](classes/term_processor)
    + Used by the QueryProcessor and the DocumentProcessor classes for the same strategy term-by-term processing

+ [*QueryProcessor*](classes/query_processor)
    + Used for converting UnprocessedQuery objects to Query objects

+ [*DocumentProcessor*](classes/document_processor)
    + Used for converting UnprocessedDocument objects to Document objects


## Relevance computing
*To be discussed*