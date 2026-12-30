# Smart Cache Eviction

Can a machine learning model decide what to evict better than classic cache policies?

A LightGBM model predicts how soon each key will be requested again. At eviction time, the cache samples 64 keys and removes the one predicted to be needed furthest in the future.

## Results

Hit rate on the last 30% of a synthetic trace (Zipfian popularity, drifting hot keys, sequential scans):

| Cache size | LRU | LFU | S3-FIFO | Learned | Belady (optimal) |
|---|---|---|---|---|---|
| 500 | 33.6% | 9.9% | 42.7% | 43.0% | 51.9% |
| 1,000 | 40.5% | 18.0% | 48.9% | 49.1% | 58.8% |
| 2,000 | 47.4% | 29.6% | 55.9% | 56.2% | 66.0% |
| 4,000 | 55.1% | 48.0% | 63.9% | 64.6% | 73.3% |

## Takeaways

- The learned policy clearly beats LRU and LFU.
- Its gain over S3-FIFO is under 1 percentage point.
- It costs about 500 µs per eviction in Python, too slow for production use.

## Run

Open `smart_cache_eviction.ipynb` in Jupyter or Google Colab and run all cells. A full run can take 10 minutes or more.

## Limitations

- Synthetic data and a single random seed.
- All objects have the same size.
- In a smaller test (80,000 requests, cache size 200), S3-FIFO beat the learned policy (43.6% vs 42.6%).

## Next steps

- Test on real cache traces.
- Reduce inference cost, possibly with C++.
- Try better features.
