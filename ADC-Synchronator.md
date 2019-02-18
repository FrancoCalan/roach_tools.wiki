**Description**: Synchronizes two ADC that are out of phase in an integer number of clock cycles, using the information of triggered controlled snapshot blocks.

**Model/BOF/configuration script examples**: [link](https://github.com/FrancoCalan/simulink_models/tree/master/Snapshots/ROACH2)

**Terminal Command**: `adc_synchronator.py adc_sync_config`

**Parameters Table**:

# ADC Synchronator Parameters

| Parameter     | Data Type  | Description                                        | Example   |
|---------------|------------|----------------------------------------------------|-----------|
| 'sync_source' | Dictionary | Information of the source (generator) for the test | Same as for [ADC5G calibration](https://github.com/FrancoCalan/roach_tools/wiki/ADC5G-Calibrator#calibration-source-information-dictionary-cal_source)|