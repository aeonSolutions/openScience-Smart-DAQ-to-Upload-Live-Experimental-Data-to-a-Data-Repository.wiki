### Partition Table for hardware with 16MB Flash SPI onboard

```
# Name,   Type, SubType,  Offset,   Size,  Flags
nvs,      data, nvs,      0x9000,   0x5000,
otadata,  data, ota,      0xe000,   0x2000,
factory,  app,  factory,  0x10000,    0x270000,
ota_0,    app,  ota_0,     ,    0x270000,
ota_1,    app,  ota_1,     ,    0x270000,
eeprom,   data, 0x99,      , 0x10000,
storage,  data, fat,       ,  0x799118,
```