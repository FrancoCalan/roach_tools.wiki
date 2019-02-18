**Description**: Continuously plots the output of a [Kesteven Filter](https://pos.sissa.it/107/023/pdf).

**Model/BOF/configuration script examples**: [link](https://github.com/FrancoCalan/simulink_models/tree/master/RFI_Mitigation)

**Terminal Command**: `kestfilt_animator.py kestfilt_config`

**Parameters Table**:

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