# NeuroPixels preprocessing toolkit

A set of codes and tools based on spikeinterface and kilorsort for preprocessing, spike sorting, and lfp extraction from binary AP data.


### Getting started
Clone a copy of the repository on your local machine.

Create a fresh conda environment by running: 

```sh
conda env create -f environment.yml
```
This should install all the basic packages. Then install Spikeinterface, Kilosort and Midicine:
```sh
python -m pip install kilosort
pip install spikeinterface[full]
pip install medicine-neuro
```
if you're using zsh terminal try:
```sh
pip install 'spikeinterface[full]'
```

### Running sorters

Here is a simple code sample for:

#### Simple sorting
```python
python pipeline.py --f 'NP_FOLDER_PATH' --sort
```

#### Simple sorting with a local work folder (when the data is on a network drive):
```python
python pipeline.py --f 'NP_FOLDER_PATH' --sort --work-dir 'LOCAL_FOLDER_PATH'
```
- Kilosort 4 outputs are written to `LOCAL_FOLDER_PATH/<probe folder name>` (e.g. `120726_g0_imec0`) and copied back next to the recording at the end of each probe (`*.dat`, `*.bin`, `*.raw` files are not copied).
- Local files are not deleted. You can remove the local folder once the copy has finished.
- Sorts whose folder already exists locally or on the server are skipped.
- `--work-dir` works the same way with the commands below; the `preprocess` folder is then also written locally and copied back.

#### Preprocess and sorting with Kilosort 4 (with Kilosort 4 builtin motion correction):

Remove bad channels ->
High pass filter ->
Phase shift ->
CAR -> Sort

```python
python pipeline.py --f 'NP_FOLDER_PATH' --preprocess --sort
```

#### Preprocess, motion correction and sorting with Kilosort 4:

Remove bad channels ->
High pass filter ->
Phase shift ->
CAR -> 
Motion correction ->
Sort

```python
python pipeline.py --f 'NP_FOLDER_PATH' --preprocess --motion 'medicine' --sort
```

#### Preprocess, multiple motion correction methods, and sorting with Kilosort 4:

Remove bad channels ->
High pass filter ->
Phase shift ->
CAR -> 
Motion correction ->
Sort

```python
python pipeline.py --f 'NP_FOLDER_PATH' --preprocess --motion 'medicine,decenter' --sort
```



