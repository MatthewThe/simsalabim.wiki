For this example, we will use the same data as for the [Quandenser+Triqler pipeline](https://github.com/statisticalbiotechnology/quandenser/wiki/Example:-Quandenser-followed-by-Tide-and-Triqler) which can be downloaded here: https://app.box.com/s/kp4219dc22l3gq27014nms8oco594c2i (2.0 GB)

## Prerequisites

- Python 2 or 3: [Download and install stand alone Python](https://www.python.org/downloads/) or [Download and install Anaconda](https://www.anaconda.com/distribution/#download-section)
- [Simsalabim](https://github.com/matthewthe/simsalabim): Install by running `pip install simsalabim` (for Anaconda, first [install pip](https://anaconda.org/anaconda/pip))
- [Dinosaur](https://github.com/fickludd/dinosaur): [Download](https://github.com/fickludd/dinosaur/releases)
- Java >= 1.8: [Java installation instructions](https://java.com/en/download/help/download_options.xml)
- Crux toolkit: [Download](http://crux.ms/download.html)
  - [Windows install](http://crux.ms/tutorials/install.html#WINDOWS) (depending on the Crux version you might need to install the Visual C++ 2013/2017 runtime libraries, but no need to install Thermo MSFileReader)
  - [OS X install](http://crux.ms/tutorials/install.html#OSX)
  - [Linux install](http://crux.ms/tutorials/install.html)
- [Triqler](https://github.com/statisticalbiotechnology/triqler): Install by running `pip install triqler`

## Run example (Windows)

To run this example, follow the steps below:

0. these steps assume that Crux is included in the [PATH environment variable](https://helpdeskgeek.com/windows-10/add-windows-path-environment-variable/), otherwise, run the commands with the respective installation directories, e.g. instead of `crux ...`, use `"C:\Program Files\crux\bin\crux" ...`
1. extract the zip files in the mzML folder, such that all the extracted mzML files are in the `mzML` folder.
2. open a Command prompt window, e.g. by pressing `Win+R`, typing `cmd.exe` and pressing Enter
3. in the command prompt, navigate to the folder where you downloaded the example files, e.g.:

        cd C:\Users\matthew\Downloads\Quandenser_example

4. run the dinosaur adapter, set the memory used for dinosaur to an appropriate value for your system, e.g. 50/75% of your available RAM:

        python3 -m simsalabim.dinosaur_adapter --dinosaur_jar_path ./Dinosaur-1.2.0.free.jar ^
             --mzml_fns mzML/A1.mzML mzML/A2.mzML mzML/A3.mzML mzML/B1.mzML mzML/B2.mzML mzML/B3.mzML ^
             mzML/C1.mzML mzML/C2.mzML mzML/C3.mzML --output_folder ./dinosaur --spectrum_output_format ms2 ^
             --dinosaur_mem 8.0

   You can verify that this succeeded if there is a file called `dinosaur/A1.recalibrated.ms2`.

5. run [tide-index](http://crux.ms/commands/tide-index.html) on the fasta file. This indexes the theoretical spectra based on the fasta file, so the search can be performed very quickly:

        crux tide-index --missed-cleavages 2 --mods-spec 2M+15.9949 ^
            --decoy-format protein-reverse iprg2016_with_labels.fasta ^
            iprg2016_with_labels.fasta.index

6. run [tide-search](http://crux.ms/commands/tide-search.html) on the recalibrated spectra files:

        crux tide-search --precursor-window 20 --precursor-window-type ppm --concat T ^
            dinosaur/A1.recalibrated.ms2 dinosaur/A2.recalibrated.ms2 dinosaur/A3.recalibrated.ms2 ^
            dinosaur/B1.recalibrated.ms2 dinosaur/B2.recalibrated.ms2 dinosaur/B3.recalibrated.ms2 ^
            dinosaur/C1.recalibrated.ms2 dinosaur/C2.recalibrated.ms2 dinosaur/C3.recalibrated.ms2 ^
            iprg2016_with_labels.fasta.index

7. run [percolator](http://crux.ms/commands/percolator.html) on the search results to increase the number of significant PSMs and calculate q-values:

        crux percolator --top-match 1 crux-output/tide-search.txt

   You can verify that Percolator succeeded if there is a file called `crux_output/percolator.target.psms.txt`.
8. combine the Quandenser output with the search results from percolator:

        python -m triqler.convert.dinosaur --file_list_file file_list.txt ^
            --psm_files crux-output/percolator.target.psms.txt,crux-output/percolator.decoy.psms.txt ^
            dinosaur/A1.feature_map.tsv dinosaur/A2.feature_map.tsv dinosaur/A3.feature_map.tsv ^
            dinosaur/B1.feature_map.tsv dinosaur/B2.feature_map.tsv dinosaur/B3.feature_map.tsv ^
            dinosaur/C1.feature_map.tsv dinosaur/C2.feature_map.tsv dinosaur/C3.feature_map.tsv ^
            --out_file triqler_input.tsv

9. run Triqler to get a list of differentially expressed proteins:

        python -m triqler --fold_change_eval 0.8 triqler_input.tsv

10. you should now see the results in the files `proteins.<i>vs<j>.tsv` where the proteins are sorted by the probability of differential abundance.

## Run example (Linux)

To run this example, follow the steps below:

1. extract the zip files in the mzML folder, such that all the extracted mzML files are in the mzML folder.
2. execute `run_dinosaur.sh`, this runs Quandenser. You can verify that it succeeded if there is a file called `dinosaur/A1/recalibrated.ms2`.
3. execute `search_dinosaur.sh`, this searches and rescores the consensus spectra against the fasta database `iprg2016_with_labels.fasta`. You can verify that it succeeded if there is a file called `crux_output/percolator.target.psms.txt`.
4. execute `triqler_dinosaur.sh`, this converts the search results into an input file for Triqler and subsequently runs Triqler. You should now see the results in the files `proteins.<i>vs<j>.tsv` where the proteins are sorted by the probability of differential abundance.

## About the dataset

The dataset features spiked-in recombinant protein fragments (PrESTs) from the Human Proteome Atlas project in a background of E. Coli. There are 3 different samples, one with only poolA proteins, one with only poolB proteins and one with both poolA and poolB proteins. Each of the samples was run with 3 technical replicates, e.g. A1, A2 and A3. Note that the file naming does not correspond to the pool naming (`A<x>.mzML` -> poolA+poolB; `B<x>.mzML` -> poolB; `C<x>.mzML` -> poolA).

The dataset is described here in more detail: https://doi.org/10.1021/acs.jproteome.7b00899