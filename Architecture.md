# Design Considerations

1. **Lightweight full-text search**
    - The purpose of this module is to provide **a lightweight and customizable full-text search for small-sized sets of structured documents** (< 10k documents of reasonable length) including additional features, such as **highlighting**, **filtering**, **pagination** etc. for environments with resource constraints (e.g., browsers).
1. **Structured Documents & Field Types**
    - Supported documents are **objects with multiple fields of different types**, such as text fields, keyword fields, number fields, date fields.
    - Searching must be possible **across all text fields or any subset of text fields**.
    - Filtering based on the other field types must be possible.
1. **JSON-serializable Search-Index** 
    - The index created for searching must be **JSON-serializable**, allowing for fetching indexes in browsers and generating them in advance. 
    - The **source documents are by default not included in the index**. Whenever access to specific source documents is required during the search routine, such as text highlighting, **the user should specify a simple async function for retrieving source documents using their IDs** (which could be a simple array lookup or an HTTP request, for example).
1. **Optimization for static indexes** 
    - The main use case addressed by this module is the **generation of static indexes**. Data structures should be **optimized for speed and resource efficiency at query-time**. 
    - Removing and editing documents dynamically **may be slow**.
1. **No external dependencies**
    - This module **tries to minimize external dependencies**, especially those that are language-specific. Other modules tend to include tokenizers, stemmers and stopword lists of different languages, which adds many unused resources and significantly increases bundle-sizes when used in browsers. Thus, **users of this module are responsible for providing such functions for their specific needs**.

# Search Algorithm

The underlying search method used for full-text search is **BM25F** (the "simple" formula, without field specific b values), which is [a variant of the BM25 algorithm for information retrieval with support for multiple streams/fields](https://www.staff.city.ac.uk/~sbrp622/papers/foundations_bm25_review.pdf#page=31). Searching across multiple fields with (optional) field-specific weights is therefore one of the core strengths of this module. BM25F is also [used](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-combined-fields-query.html) by Elasticsearch in the `combined_fields` query type. To ensure the implementation is correct, tests [exist](https://github.com/olastor/picosearch/blob/main/test/scoring.spec.ts) that check on some datasets of the [BEIR benchmark](https://github.com/beir-cellar/beir/) whether the ndcg10 norm is above a minimum expected value (of other known BM25 baselines).

Hence, all fields in an index **must use the same text preprocessing steps** (tokenizer, analyzer) and cannot use, e.g. language-specific analyzers (as in other search engines). When multiple analyzers need to be used, multiple indexes must be created.

# Field Types

## Text

Text fields are used for performing full-text search as described above. At index and query time, a tokenizer and analyzer is required for preprocessing texts and queries. It is not possible to use text fields for filtering or exact matches, which is possible with the Keyword field.

## Keyword

Keyword fields are meant for storing short strings (or an array of strings), usually containing information such as a category, tags or so on. They can be used for fuzzy matching or filtering, but not for a scored full-text search.

## Number

Number fields store numeric values and can be used for filtering or range filtering.

## Date

Date fields store dates, formatted as number.

# Comparisons
