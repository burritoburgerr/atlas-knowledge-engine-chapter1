
Atlas Knowledge Engine
Chapter 1 · Search efficiency and memory analysis
How many searches justify building an index? In the saved run with 10,000 synthetic records, a Python dictionary earned back its construction time after about four random lookups. When every search targeted the last item in the list, it took just two.

Read the notebook · Run in Google Colab

The experiment
Atlas represents a piece of knowledge as a node with a name and a value. Given a name like Node 9999, how quickly can Python return Evidence 9999?

The notebook compares two ways to answer that question using the same records.

List scan — Check each name in order until it matches. The last item takes a full scan, or O(n) time.
Dictionary lookup — Build an index once with dict(records), then retrieve each value by name in O(1) time on average. Building the index takes O(n) time and additional memory.
The notebook checks that both methods return the same answers before timing them.

Results from the saved run
Search workload at 10,000 records	List per search	Dictionary per search	Estimated break-even
Last record every time	234.867 µs	0.033 µs	2 searches
1,000 randomly sampled existing keys	104.5 µs	0.030 µs	4 searches
The index took 417.338 µs to build. Each random lookup saved about 104.473 µs on average. Dividing the build cost by the savings gives the estimated number of searches needed to recover that cost.

from math import ceil

build_us = 417.338
saved_per_search_us = 104.473
break_even = ceil(build_us / saved_per_search_us)  # 4 searches
For a single lookup in an existing list, scanning was cheaper in this run. Repeated searches made the index worthwhile.

What did the speed cost?
At 50,000 nodes, the original list and its records occupied about 7,089 KiB in the traced allocations. Keeping the list and adding a dictionary used another 1,881 KiB, an increase of about 27%.

The notebook uses sys.getsizeof() to compare the containers themselves and tracemalloc to estimate additional Python allocations. These measurements exclude some process memory and should not be read as total system RAM usage.

Reproduce the results
Open the notebook in Colab and run all cells from top to bottom. The notebook generates the records in memory. No downloads, API keys, or Obsidian vault are required for the dataset.

To run locally, download the notebook and run these commands in its folder with Python 3 installed.

python -m pip install jupyterlab matplotlib
python -m jupyterlab AtlasKnowledgeEngine.ipynb
The timing experiments use Python’s timeit and report the fastest of five batches. A fixed random seed makes the sample repeatable. The two charts show how lookup time and container memory change from 100 to 50,000 nodes. The time chart uses a logarithmic scale so both series remain visible.

Scope and limitations
The benchmark uses unique names and successful exact-key lookups. It leaves open how Atlas should handle duplicate note titles, missing keys, or questions phrased in natural language. Timings vary with hardware, Python version, and runtime load. The four-search threshold is a result to reproduce on your own workload.

Next question: How well can measurements from small datasets predict search time for larger ones?

