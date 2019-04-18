## Methods
### setReturnedDataType
 _Changes the data type in "ON_READ_DATA" event_
> Default: INTARRAY

Params:

|TYPE|REQUIRED|
| - | - |
| number  | yes  |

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
| number  | yes  |

```javascript
RNSerialport.setInterface(1)
```
