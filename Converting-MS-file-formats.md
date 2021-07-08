I've been tried RawConverter, MSConvert, but have no luck on transferring raw file to mzML or other format types! Finally find this program: [ThermoRawFileParser](https://github.com/compomics/ThermoRawFileParser)!

### Installation
First log in to terra and change directory to your working directory.
```bash
ssh username@terra.tamu.edu

cd $SCRATCH/software
```
I created this software folder before and installed all my software in there.

Download the ThermoRawFileParser and decompress it following the author's instructions.
```bash
mkdir ThermoRawFileParser
cd ThermoRawFileParser
wget https://github.com/compomics/ThermoRawFileParser/releases/download/v1.3.4/ThermoRawFileParser.zip
unzip ThermoRawFileParser.zip
```
Now you will see an executable file `ThermoRawFileParser.exe` inside the folder.

This file runs with [Mono](https://www.mono-project.com/), a platform can let applications run across different operating system. Fortunately, this is already installed in the TAMU HPC system, we can load the module directly. 
```bash
module load Mono
```
Now, if you type in your terminal: 
```bash
mono
```
You will see a help page printed on your screen. If `mono` works for you, let's try ThermoRawFileParser by typing:
```bash
mono $SCRATCH/software/ThermoRawFileParser/ThermoRawFileParser.exe -h
```
If this command print out a help page on your screen, like this, it is ready to work! 
```txt
Usage is ThermoRawFileParser.exe [subcommand] [options]
optional subcommands are xic|query (use [subcommand] -h for more info]):
  -h, --help                 Prints out the options.
      --version              Prints out the version of the executable.
  -i, --input=VALUE          The raw file input (Required). Specify this or an
                               input directory -d.
  -d, --input_directory=VALUE
                             The directory containing the raw files (Required).
                               Specify this or an input raw file -i.
  -o, --output=VALUE         The output directory. Specify this or an output
                               file -b. Specifying neither writes to the input
                               directory.
  -b, --output_file=VALUE    The output file. Specify this or an output
                               directory -o. Specifying neither writes to the
                               input directory.
  -s, --stdout               Write to standard output. Cannot be combined with
                               file or directory output. Implies silent logging,
                                i.e. logging level 0
  -f, --format=VALUE         The spectra output format: 0 for MGF, 1 for mzML,
                               2 for indexed mzML, 3 for Parquet. Defaults to
                               indexed mzML if no format is specified.
  -m, --metadata=VALUE       The metadata output format: 0 for JSON, 1 for TXT.
  -c, --metadata_output_file=VALUE
                             The metadata output file. By default the metadata
                               file is written to the output directory.
  -g, --gzip                 GZip the output file.
  -p, --noPeakPicking[=VALUE]
                             Don't use the peak picking provided by the native
                               Thermo library. By default peak picking is
                               enabled. Optional argument allows disabling peak
                               peaking only for selected MS levels and should
                               be a comma-separated list of integers (1,2,3)
                               and/or intervals (1-3), open-end intervals (1-)
                               are allowed
  -z, --noZlibCompression    Don't use zlib compression for the m/z ratios and
                               intensities. By default zlib compression is
                               enabled.
  -a, --allDetectors         Extract additional detector data: UV/PDA etc
  -l, --logging=VALUE        Optional logging level: 0 for silent, 1 for
                               verbose.
  -e, --ignoreInstrumentErrors
                             Ignore missing properties by the instrument.
  -x, --includeExceptionData Include reference and exception data
  -L, --msLevel=VALUE        Select MS levels (MS1, MS2, etc) included in the
                               output, should be a comma-separated list of
                               integers (1,2,3) and/or intervals (1-3), open-
                               end intervals (1-) are allowed
  -P, --mgfPrecursor         Include precursor scan number in MGF file TITLE
  -u, --s3_url[=VALUE]       Optional property to write directly the data into
                               S3 Storage.
  -k, --s3_accesskeyid[=VALUE]
                             Optional key for the S3 bucket to write the file
                               output.
  -t, --s3_secretaccesskey[=VALUE]
                             Optional key for the S3 bucket to write the file
                               output.
  -n, --s3_bucketName[=VALUE]
                             S3 bucket name
```

### Convert thermo RAW file to mzML
Put all your raw files in one folder, the program will find all the `.raw` files and convert them at once.
```bash
# create an output file folder
mkdir $SCRATCH/data/mzML
mono $SCRATCH/software/ThermoRawFileParser/ThermoRawFileParser.exe -d=/path/to/your/raw/file -o=/path/to/mzML/ -f=1
```
`-f=1` here means we want to output the format as mzML. It can be set as `-f=0` to output mgf file.

When it runs, it prints out this information on your screen:
```txt
2021-06-09 12:18:33 INFO Finished parsing ./2.raw
2021-06-09 12:18:33 INFO Started parsing ./5.raw
2021-06-09 12:18:36 INFO Processing 32880 MS scans
10% 20% 30% 40% 50% 60% 70% 80% 90% 100%
......
```
And you will find your raw files are successfully converted to mzML format in the `mzML` folder! 

## convert raw format to ms2
The above program only converts raw file into `mzML` or `mgf` formats. ProLuCID prefers to use `ms2`. Here we use another program [raw2ms](https://www.pepchem.org/download/converter.html). 

Download the program:
```bash
cd /your/software/folder
wget http://pepchem.org/Bathy_Home/Download_files/raw2ms_osx_0.85.zip
# unzip file
unzip raw2ms_osx_0.85.zip
# you see the file as 'raw2ms_osx_0.85'. Then we need to make it executable:
chmod u+x raw2ms_osx_0.85
```
Now, the file name turns green when you list the file with `ls`. You can also do 
```bash
ls -l
```
"-rwxrwxr-x" should show in the beginning of the line of file `raw2ms_0.85_x64`. Now it means it is executable.

To convert raw file into ms2, do:
```bash
cd /your/data/folder
/path/to/raw2ms_0.85_x64 your_raw_file # replace your_raw_file with the raw file name
```

To run all raw files as once:
```bash
for file in /your/data/folder/*raw
do
/path/to/raw2ms_0.85_x64 $file
done
```
Both ms1 and ms2 are output. Then we need to delete all ms1 format files:
```bash
rm *ms1
```