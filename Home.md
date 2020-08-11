# Elastiknn Roadmap

Here's an approximate roadmap for Elastiknn progress.
You can track specific tickets more precisely in the [General project](https://github.com/alexklibisz/elastiknn/projects/1).

- [x] Fast* exact queries for all similarity functions.
- [x] Approximate queries using the canonical LSH schemes from [Mining Massive Datasets](http://www.mmds.org/)
- [x] AWS infrastructure for large-scale benchmarks.
- [x] Fast* approximate queries.
- [x] Permutation LSH for Angular and L2 similarity.
- [x] Multiprobe LSH for L2 similarity.
- [ ] Re-run large-scale benchmarks and report results and best model settings.
- [ ] Submit Elastiknn to the ann-benchmarks project using the best model settings.
- [ ] Example Python notebook for visual search on the [Amazon reviews](http://jmcauley.ucsd.edu/data/amazon/links.html) dataset.
- [ ] More advanced approximate algorithms (permutation LSH, multiprobe LSH, cross-polytope LSH, longest common substring LSH, etc.)
- [ ] Example application providing a search interface to the Amazon reviews dataset using word vectors for text search and image vectors for visual search.

```
* By "fast", I mean, when profiled in VisualVM, it's obvious why a particular section of the code is a bottleneck, and there's no obvious way to reduce the bottleneck.
  For example, with approximate queries, it makes sense that the main bottleneck is iterating over the hashes and building up a list of documents matching the hashes.
```