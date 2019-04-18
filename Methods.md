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