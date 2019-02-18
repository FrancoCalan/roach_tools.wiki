**Description**: Plots spectrogram data (freq v/s time) read from a DRAM block.

**Model/BOF/configuration script examples**: [link](https://github.com/FrancoCalan/simulink_models/tree/master/DRAM)

**Terminal Command**: `spectrogram_plotter.py specgram_config`

**Parameters Table**:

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