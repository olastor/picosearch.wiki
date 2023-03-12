# Design Considerations

The purpose of this module is to provide **a lightweight and customizable full-text search for small-sized sets of structured documents** (< 10k documents of reasonable length) including additional features, such as **highlight**, **filtering**, **pagination** etc.

Supported documents are **objects with multiple fields of different types**, such as text fields, keyword fields, number fields, date fields. Searching must be possible **across all text fields or any subset of text fields**. Filtering based on the other field types must be possible.

The index created for searching must be **JSON-serializable**, allowing for fetching indexes in browsers and generating them in advance. The **source documents are by default not included in the index**. Whenever access to specific source documents is required during the search routine, such as text highlighting, **the user should specify a simple async function for retrieving specific documents by their ID** (which could be a simple array lookup or an HTTP request).

This module **tries to minimize external dependencies**, especially those that are language-specific. Other modules tend to include tokenizers, stemmers and stopword lists of different languages, which adds many unused resources and significantly increases bundle-sizes when used in browsers. Thus, **users of this module are responsible for providing such functions for their specific needs**.

# Search Algorithm

# Comparisons