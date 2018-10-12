# Usage

You may run the following command to find a list of flags and shortcuts that the tool supports:
```bash
wwiseutil.exe -h
```

## Unpack

To unpack a SoundBank or File Package use the following command:

```bash
wwiseutil.exe -unpack -filepath em118_vo.nbnk -output em118\
```

`-f(ilepath)` specifies the path to the `.bnk`, `.nbnk`, `.pck` or `.npck` file to unpack.

`-o(utput)` specifies the new directory that will be created to unpack the `.wem` files into.

## Replace

To replace the `wems` within a SoundBank or File Package use the following command:

```bash
wwiseutil.exe -replace -bnkpath em118_vo.nbnk -target wems\ -output newbank.nbnk
```
`-f(ilepath)` specifies the path to the `.bnk`, `.nbnk`, `.pck` or `.npck` file to use as a source; replacement wems will replace the wems inside of this file.

`-t(arget)` specifies a path to a directory that will be used to gather wem replacements. This directory will be searched for all compatible `.wem` files. Their filenames will be used as an index to the target wems to replace, starting at 1. For example, a `002.wem` file in this directory will replace the second wem in the original source with the contents of that file. To file out what the indexes are for each `.wem` file in a SoundBank or File Package, first run the unpack command. These `.wem` files must __not__ be manually padded; the tool will automatically add padding as needed.

`-o(utput)` specifies the path to the new SoundBank or File Package to create, with replacement wems and updates applied.

## Verbose

Adding `-v(erbose)` to any command will display additional information about the source SoundBank or File Package. This generally includes header information and wem file information.