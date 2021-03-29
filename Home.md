# Elastiknn Roadmap

Here's an approximate roadmap for Elastiknn progress.
You can track specific tickets more precisely in the [General project](https://github.com/alexklibisz/elastiknn/projects/1).

- [x] Fast exact queries for all similarity functions.
- [x] Approximate queries using the canonical LSH schemes from [Mining Massive Datasets](http://www.mmds.org/)
- [x] AWS infrastructure for large-scale benchmarks.
- [x] Fast approximate queries.
- [x] Permutation LSH for Angular and L2 similarity.
- [x] Multiprobe LSH for L2 similarity.
- [x] Re-run large-scale benchmarks and report results and best model settings.
- [x] Submit Elastiknn to the ann-benchmarks project using the best model settings.
- [x] Example Python notebook for visual search on the [Amazon reviews](http://jmcauley.ucsd.edu/data/amazon/links.html) dataset.
- [ ] ~~Example application providing a search interface to the Amazon reviews dataset using word vectors for text search and image vectors for visual search.~~
- [ ] More advanced approximate algorithms (cross-polytope LSH, longest common substring LSH, will probably find more)