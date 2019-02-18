Table of basic parameters for a configuration script:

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
| bw         | Integer   | Bandwidth in MHz used for plotting/simulation purposes. Must be 2*sampling_frequency. No needed when no using ADC | 1000 |

Configuration Sricpt example:

```python
# Basic settings
simulated  = False
roach_ip   = '192.168.1.12' # Change this to your ROACH IP address
roach_port = 7147
upload     = True  # This don't work in ROACH1, use False and upload the .bof file manually
program    = True
boffile    = 'tut1_roach2.bof.gz' # Change this to your .bof/.bof.gz filepath
set_regs   = [{'name' : 'a', 'val' : 10}, {'name' : 'b', 'val' : 20}]
reset_regs = ['counter_ctrl']
```