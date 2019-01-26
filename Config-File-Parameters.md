# Table of Contents
1. [Basic Parameters](https://github.com/FrancoCalan/roach_tools/wiki/Config-File-Parameters#basic-parameters)
2. [Snapshot Parameters](https://github.com/FrancoCalan/roach_tools/wiki/Config-File-Parameters#snapshot-parameters)
3. [Spectrometer Parameters](https://github.com/FrancoCalan/roach_tools/wiki/Config-File-Parameters#spectrometer-parameters)
4. [ADC5G Calibration Parameters](https://github.com/FrancoCalan/roach_tools/wiki/Config-File-Parameters#adc5g-calibration-parameters)
5. [ADC Synchronator Parameters](https://github.com/FrancoCalan/roach_tools/wiki/Config-File-Parameters#adc-synchronator-parameters)
6. [DRAM Spectrogram Parameter](https://github.com/FrancoCalan/roach_tools/wiki/Config-File-Parameters#dram-spectrogram-parameters) 
7. [Frequency Responce Paramters](https://github.com/FrancoCalan/roach_tools/wiki/Config-File-Parameters#frequency-response-parameters)
8. [Kestfilt Parameters](https://github.com/FrancoCalan/roach_tools/wiki/Config-File-Parameters#kestfilt-parameters)

# Basic Parameters

| Parameter  | Data Type | Description                                                  | Example            |
|------------|-----------|--------------------------------------------------------------|--------------------|
| simulated  | Boolean   | True: run in simulation <br/>False: run in real ROACH        | True               |
| roach_ip   | String    | ROACH IP address in the local network                        | '192.168.1.11'     |
| roach_port | Integer   | TCP port for ROACH communication                             | 7147               |
| upload     | Boolean   | True: upload .bof/bof.gz model into ROACH <br>False: do not. ROACH2 only.  | False|
| program    | Boolean   | True: program FPGA with the .bof model <br>False: do not     | False              |
| boffile    | String    | Filepath of the .bof to upload/program                       | 'folder/model.bof' |
| set_regs   | List      | Dictionaries with the names and the values of the registers to set at startup. Must use the 'name' and 'val' keys respectively | [{'name' : 'snap_trig', 'val' : 1}] |
| reset_regs | List      |  Names of the registers to reset (->1->0) at startup         | ['cnt_rst']        |
| bw         | Integer   | Bandwidth used for plotting/simulation purposes              | 1000               |

# Snapshot Parameters

| Parameter    | Data Type | Description                                 | Example                  |
|--------------|-----------|---------------------------------------------|--------------------------|
| snapshots    | List      | Snapshot block names in the model            | ['adcsnap0', 'adcsnap1'] |
| snap_samples | Integer   | Number of samples from the snapshot to plot | 256                      |

# Spectrometer Parameters

| Parameter   | Data Type  | Description                                                       | Example            |
|-------------|------------|-------------------------------------------------------------------|--------------------|
| plot_titles | List       | Titles for the plots (the number must match with spectra to plot) | ['ZDOK0', 'ZDOK1'] |
| spec_info   | Dictionary | Information of the brams containing the spectral power data. [See below](https://github.com/FrancoCalan/roach_tools/wiki/Config-File-Parameters#spectrometer-information-dictionary-spec_info) | [See below](https://github.com/FrancoCalan/roach_tools/wiki/Config-File-Parameters#spectrometer-information-dictionary-spec_info) |

### Spectrometer Information Dictionary (spec_info)
The spec_info parameter must be a dictionary with the information of the brams containing the spectra data. The dictionary format is the same as for the CalanFpga's get_bram_list2d_data() function with the added 'acc_len_reg' entry:

| Key           | Value Data Type    | Value Description                                 | Example |
|---------------|--------------------|---------------------------------------------------|---------|
| 'addr_width'  | Integer            | brams address width in bits                       | 9       |
| 'word_width'  | Integer            | brams word width in bits                          | 64      |
| 'data_type'   | String             | datatype of spectral data in brams (Numpy format) | '>u8    |
| 'acc_len_reg' | String             | Name of the FPGA register with the accumulation length number | 'acc_len' |
| 'bram_list2d' | List               | List of list of bram names in model. Inner list correspond to interleaved data from same spectrum | [ ['dout0_0', 'dout0_1', 'dout0_2', 'dout0_3'], ['dout1_0', 'dout1_1', 'dout1_2', 'dout1_3'] ] |

For more information on Numpy datatype strings see [here](https://docs.scipy.org/doc/numpy/reference/arrays.dtypes.html). All the information should be contained in a single dictionary, so the spec_info parameter should look like this in the config file:

```python
spec_info = {'addr_width'   : 9,
             'word_width'   : 64,
             'data_type'    : '>u8',
             'acc_len_reg'  : 'acc_len',
             'bram_list2d'  :
             [['dout0_0', 'dout0_1', 'dout0_2', 'dout0_3'],
              ['dout1_0', 'dout1_1', 'dout1_2', 'dout1_3']]}
```
The spectra_animator.py script assumes you implement accumulation controlled by an acc_len register, if that is not your case, you'll have to implement your own spectrometer script.

# ADC5G Calibration Parameters

| Parameter      | Data Type  | Description                                                  | Example        |
|----------------|------------|--------------------------------------------------------------|----------------|
| snapshots_info | List       | Information of the snapshot blocks in the model              | [See below](https://github.com/FrancoCalan/roach_tools/wiki/Config-File-Parameters#snapshots_info) |
| cal_source     | Dictionary | Information of the source (generator) used to generate the calibration tone | [See below](https://github.com/FrancoCalan/roach_tools/wiki/Config-File-Parameters#calibration-source-information-dictionary-cal_source)|
| do_mmcm        | Boolean    | Perform MMCM calibration*                                    | True           |
| do_ogp         | Boolean    | Perform OGP calibration                                      | True           |
| do_inl         | Boolean    | Perform INL calibration                                      | True           |
| load_ogp       | Boolean    | Load OGP calibration (no needed if do_ogp=True)              | False          |
| load_mmcm      | Boolean    | Load INL calibration (no needed if do_inl=True)              | False          |
| plot_snapshots | Boolean    | Plot snaptshots to check calibration                         | True           |
| plot_spectra   | Boolean    | Plot spectra to check calibration                            | True           |
| caldir         | String     | Directory where to save calibration files. Created if needed | 'calibrations' |
| loaddir        | String     | Directory where to search calibration files when loading | 'calibrations_0000-00-00 00:00:00'

* For more information of the calibrations see https://sites.google.com/site/calandigital/home/tutorials/calibrating-and-synchronizing-roach2-adcs

### Snapshots_info
The snapshots_info parameter is a list with dictionaries containing the snapshot info. The dictionary format is:

| Key   | Value Data Type    | Value Description                                 | Example      |
|-------|--------------------|---------------------------------------------------|--------------|
| zdok  | Integer            | ZDOK port number of the snapshot's ADC            | 1            |
| names | List               | List of the snapshot names associated to the ZDOK | ['adcsnap0'] |

snapshots_info parameter example:
```python
snapshots_info = [{'zdok' : 0, 'names' : ['adcsnap0']},
                  {'zdok' : 1, 'names' : ['adcsnap1']}]
```

### Calibration Source Information Dictionary (cal_source)
The cal_source dictionary contains the information to automatically set the source for the ADC5G calibration.

| Key          | Value Data Type | Description                                          | Example |
|--------------|-----------------|------------------------------------------------------|---------|
| 'type'       | String          | Generator type (defines the communication protocol)* | 'visa'  |
| 'connection' | String          | Visa connection  information string                  | 'TCPIP::192.168.1.39::INSTR' |
| 'def_freq'   | Integer         | Frequency in MHz to set the source for the calibration | 10 |
| 'def_power'  | Integer         | Power in dBm to set the source for the calibration     | -3 |

*. Currently implemented: 'visa' (standard visa protocol), and 'anritsu' protocol.

# ADC Synchronator Parameters

| Parameter     | Data Type  | Description                                        | Example   |
|---------------|------------|----------------------------------------------------|-----------|
| 'sync_source' | Dictionary | Information of the source (generator) for the test | Same as for [ADC5G calibration](https://github.com/FrancoCalan/roach_tools/wiki/Config-File-Parameters#calibration-source-information-dictionary-cal_source)|

# DRAM Spectrogram Parameters
| Parameter       | Data Type  | Description                                        | Example   |
|-----------------|------------|----------------------------------------------------|-----------|
| 'specgram_info' | Dictionary | Information of the DRAM memory and the spectrogram data saved in it | [See below](https://github.com/FrancoCalan/roach_tools/wiki/Config-File-Parameters#dram-spectrogram-information-dictionary-specgram_info)|

### DRAM Spectrogram Information Dictionary (specgram_info) 
| Key           | Value Data Type    | Value Description                                      | Example |
|---------------|--------------------|--------------------------------------------------------|---------|
| 'addr_width'  | Integer            | dram address width in bits                             | 24      |
| 'word_width'  | Integer            | dram word width in bits                                | 128     |
| 'data_type'   | String             | datatype of spectral data in dram (Numpy format)       | '>u8    |
| 'n_channels'  | Integer            | Number of channels of each spectrum in the spectrogram | 4096    |

specgram_info parameter example:
```python
specgram_info = {'addr_width' : 22,
                 'word_width' : 128,
                 'data_type'  : '>i4',
                 'n_channels' : 4096}
```

# Frequency Response Parameters
| Key         | Value Data | Value Description                                  | Example |
|-------------|------------|----------------------------------------------------|---------|
| test_source | Dictionary | Information of the source (generator) for the test | Same as for [ADC5G calibration](https://github.com/FrancoCalan/roach_tools/wiki/Config-File-Parameters#calibration-source-information-dictionary-cal_source)|
| chnl_step   | Integer    | Frequency step in number of channels used to compute the transfer function | 10 |
| datadir     | String     | Folder name where to save the results (is created if doesn't exist) | 'transfer_function' |
| pause_time  | Float      | Time in seconds to wait between frequency changes. Use longer waits for slow changing sources | 0.1 |

The frequency response script also needs a spec_info parameter from the spectrometer script in order to get the spectral data. It uses the first bram list of spec_info and ignore the others if they exist.

# Kestfilt Parameters

| Parameter      | Data Type  | Description | Example |
|----------------|------------|-------------|---------|
| conv_info_chnl | Dictionary | Information of the brams containing the convergence data for a single channel | [See below](https://github.com/FrancoCalan/roach_tools/wiki/Config-File-Parameters#conv_info_chnl-example) |
| conv_info_max  | Dictionary | Information of the bram containing the convergence data for the maximum power channel | [See below](https://github.com/FrancoCalan/roach_tools/wiki/Config-File-Parameters#conv_info_max-example) |
| conv_info_mean | Dictionary | Information of the bram containing the convergence data for the mean power of all channels | [See below](https://github.com/FrancoCalan/roach_tools/wiki/Config-File-Parameters#conv_info_mean-example) |
| inst_chnl_info | Dictionary | Information of the brams containing the stability data of the filter | [See below](https://github.com/FrancoCalan/roach_tools/wiki/Config-File-Parameters#inst_chnl_info-example) |

### conv_info_chnl example
``` python
conv_info_chnl = {'addr_width' : 10,
                  'word_width' : 32,
                  'data_type'  : '>i4',
                  'bram_list'  : ['dout_chnl_real2', 'dout_chnl_imag2']}
```

### conv_info_max example
``` python
conv_info_max  = {'addr_width' : 10,
                  'word_width' : 64,
                  'data_type'  : '>u8',
                  'bram_name'  : 'dout_chnl_max'}
```

### conv_info_mean example
``` python
conv_info_mean = {'addr_width' : 10,
                  'word_width' : 64,
                  'data_type'  : '>u8',
                  'bram_name'  : 'dout_chnl_mean'}
```

### inst_chnl_info example
``` python
inst_chnl_info = {'addr_width'   : 10,
                  'word_width'   : 32,
                  'data_type'    : '>i4',
                  'bram_list2d'  : [['dout_chnl_real0', 'dout_chnl_imag0'],
                                    ['dout_chnl_real1', 'dout_chnl_imag1']]}
```