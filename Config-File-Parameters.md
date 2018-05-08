# Basic Parameters

| Parameter  | Data Type | Description                                                  | Example            |
|------------|-----------|--------------------------------------------------------------|--------------------|
| simulated  | Boolean   | True: run in simulation <br/>False: run in real ROACH        | True               |
| roach_ip   | String    | ROACH IP address in the local network                        | '192.168.1.11'     |
| roach_port | Integer   | KATCP port for ROACH communication                           | 7147               |
| upload     | Boolean   | True: upload .bof/bof.gz model into ROACH <br>False: do not  | False              |
| program    | Boolean   | True: program FPGA with the .bof model <br>False: do not     | False              |
| boffile    | String    | Filepath of the .bof to upload/program                       | 'folder/model.bof' |
| set_regs   | List      | Dictionaries with the names and the values of the registers to set at startup. Must use the 'name' and 'val' keys respectively | [{'name' : 'snap_trig', 'val' : 1}] |
| reset_regs | List      |  Names of the registers to reset (->1->0) at startup.        | ['cnt_rst']        |
| bw         | Integer   | Bandwidth used for plotting/simulation purposes              | 1000               |

# Snapshot Parameters

| Parameter    | Data Type | Description                                 | Example                  |
|--------------|-----------|---------------------------------------------|--------------------------|
| snapshots    | List      | Names of the snapshot blocks in the model   | ['adcsnap0', 'adcsnap1'] |
| snap_samples | Integer   | Number of samples from the snapshot to plot | 256                      |

# Spectrometer Parameters

| Parameter   | Data Type  | Description                                                       | Example            |
|-------------|------------|-------------------------------------------------------------------|--------------------|
| plot_titles | List       | Titles for the plots (the number must match with spectra to plot) | ['ZDOK0', 'ZDOK1'] |
| dBFS_const  | Integer    | Offset to scale the spectra power to [dBFS](https://en.wikipedia.org/wiki/DBFS) | 81   | 
| spec_info   | Dictionary | Information of the brams containing the spectral power data. See below | See below     |

### Spectrometer Information Dictionary (spec_info)

# ADC Sync Parameters