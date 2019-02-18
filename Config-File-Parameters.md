# Table of Contents
6. [DRAM Spectrogram Parameter](https://github.com/FrancoCalan/roach_tools/wiki/Config-File-Parameters#dram-spectrogram-parameters) 
7. [Frequency Responce Paramters](https://github.com/FrancoCalan/roach_tools/wiki/Config-File-Parameters#frequency-response-parameters)
8. [Kestfilt Parameters](https://github.com/FrancoCalan/roach_tools/wiki/Config-File-Parameters#kestfilt-parameters)

# Basic Parameters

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