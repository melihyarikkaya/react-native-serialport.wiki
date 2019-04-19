## Methods
### setReturnedDataType
 _Changes the data type in "ON_READ_DATA" event_
> Default: INTARRAY

Params:

|TYPE|REQUIRED|
| - | - |
| number  | yes for call  |

```javascript
import { definitions } from "react-native-serialport
RNSerialport.setReturnedDataType(
  definitions.RETURNED_DATA_TYPES.HEXSTRING
)
// or
RNSerialport.setReturnedDataType(
  definitions.RETURNED_DATA_TYPES.INTARRAY
) 
```

***

### setInterface
 _Changes the serial interface_
> Default: -1

Params:

|TYPE|REQUIRED|
| - | - |
| number  | yes for call |

```javascript
RNSerialport.setInterface(1)
```

***

### setDriver
 _Changes the driver_
> Default: AUTO

Params:

|TYPE|REQUIRED|
| - | - |
| string  | yes for call|

```javascript
import { definitions } from "react-native-serialport
RNSerialport.setDriver(definitions.DRIVER_TYPES.AUTO)
```

***

### setDataBit
 _Changes the data bit_
> Default: DATA_BITS_8

Params:

|TYPE|REQUIRED|
| - | - |
| number  | yes for call  |

```javascript
import { definitions } from "react-native-serialport
RNSerialport.setDataBit(definitions.DATA_BITS.DATA_BITS_8)
```

***

### setStopBit
 _Changes the stop bit_
> Default: STOP_BITS_1

Params:

|TYPE|REQUIRED|
| - | - |
| number  | yes for call  |

```javascript
import { definitions } from "react-native-serialport"
RNSerialport.setStopBit(definitions.STOP_BITS.STOP_BITS_1)
```

***

### setParity
 _Changes the parity_
> Default: PARITY_NONE

Params:

|TYPE|REQUIRED|
| - | - |
| number  | yes for call  |

```javascript
import { definitions } from "react-native-serialport"
RNSerialport.setParity(definitions.PARITIES.PARITY_NONE)
```

***

### setFlowControl
 _Changes the flow control mode_
 > Default: FLOW_CONTROL_OFF

Params:

|TYPE|REQUIRED|
| - | - |
| number  | yes for call  |

```javascript
import { definitions } from "react-native-serialport"
RNSerialport.setFlowControl(definitions.FLOW_CONTROLS.FLOW_CONTROL_OFF)
```

***

### loadDefaultConnectionSetting
 _Loads the default settings_
> Defaults:
> DATA_BIT: DATA_BITS_8  
> STOP_BIT: STOP_BITS_1  
> PARITY: PARITY_NONE  
> FLOW_CONTROL:  FLOW_CONTROL_OFF  

No Params
```javascript
RNSerialport.loadDefaultConnectionSetting();
```

***

### setAutoConnectBaudRate
  _Changes baud rate to be used on automatic connection_
 
`Used before starting the service.`

> Default: 9600

Params:

|TYPE|REQUIRED|
| - | - |
| number  | yes for call  |

```javascript
import { definitions } from "react-native-serialport"
RNSerialport.setAutoConnectBaudRate(115200)
```

***

### setAutoConnect
 _Turns automatic connection on or off_
> Default: off

Params:

|TYPE|REQUIRED|
| - | - |
| boolean  | yes for call  |

```javascript
import { definitions } from "react-native-serialport"
RNSerialport.setAutoConnect(true)
```