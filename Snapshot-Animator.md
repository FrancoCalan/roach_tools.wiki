**Description**: Continuously plot the snapshot data read from a snapshot block.

**Model/BOF/configuration script examples**: [ROACH1](https://github.com/FrancoCalan/simulink_models/tree/master/Snapshots/ROACH1), [ROACH2](https://github.com/FrancoCalan/simulink_models/tree/master/Snapshots/ROACH2)

**Terminal Command**: `snapshot_animator.py snap_config`

**Parameters Table**:

| Parameter    | Data Type | Description                                 | Example                  |
|--------------|-----------|---------------------------------------------|--------------------------|
| snapshots    | List      | Snapshot block names in the model           | ['adcsnap0', 'adcsnap1'] |
| snap_samples | Integer   | Number of samples from the snapshot to plot | 256                      |

