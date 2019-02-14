**Description**: Continuously plot spectral data saved in bram blocks.

**Model/BOF/configuration script examples**: [link](https://github.com/FrancoCalan/simulink_models/tree/master/Spectrometers)

**Terminal Command**: `spectra_animator.py spec_config`

**Parameters Table**:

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
The `spectra_animator.py` script assumes you implement accumulation controlled by an acc_len register, if that is not your case, you'll have to implement your own spectrometer script.

