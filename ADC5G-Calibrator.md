**Description**: Calibrates ADC5G ADC using the info of snapshot data. Performs MMCM, OGP and INL calibrations.

**Model/BOF/configuration script examples**: [link](https://github.com/FrancoCalan/simulink_models/tree/master/Snapshots/ROACH2)

**Terminal Command**: `adc5g_calibrator.py snap_config`

**Parameters Table**:

| Parameter      | Data Type  | Description                                                  | Example        |
|----------------|------------|--------------------------------------------------------------|----------------|
| snapshots_info | List       | Information of the snapshot blocks in the model              | [See below](https://github.com/FrancoCalan/roach_tools/wiki/ADC5G-Calibrator#snapshots_info) |
| cal_source     | Dictionary | Information of the source (generator) used to generate the calibration tone | [See below](https://github.com/FrancoCalan/roach_tools/wiki/ADC5G-Calibrator#calibration-source-information-dictionary-cal_source)|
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

*. Currently implemented: 'visa' (standard visa protocol), and 'anritsu' protocol. Use 'sim' to manually control the generator.