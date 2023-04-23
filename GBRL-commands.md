[Home](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki) >> Setup and Configure the Smart DAQ >> GBRL Commands

<br>

Communication with the smart device can be done using any open-source BLE terminal App. It utilizes Garble commands ([GBRL](https://github.com/gnea/grbl/wiki)) to do setup, configuration, and data measurements visualization in a text format. 

<br>

### Device GBRL Commands
                    - $help $?                           - View available GBRL commands
                    - $ver                               - Device Firmware Version
                    - $firmware update                   - Update the Device with a newer Firmware
                    - $firmware cfg [on/auto/manual]     - Configure Firmware updates
                    - $dt                                - Device Time
                    - $settings reset                    - reset Settings to Default values
                    - $set dn [name]                     - Set device BLE name (max 20 chars)
                    - $set pwd [password]                - Set device access password
                    - $history                           - Measurements History
                    - $wifi status                       - View WIFI status
                    - $wifi networks                     - View configured WIFI networks
                    - $wifi ssid [network name]          - Add WIFI Network
                    - $wifi clear                        - Clear WIFI credentials
                    - $dt                                - Device Time
                    - $debug [on/off] [ble/ uart / all]  - Output Debug
                    - $debug status                      - View Debug cfg
                    - debug repository [on/off]          - Save Debug data in the data repository
                    - $debug verbose  [on/off]           - Output all debug messages
                    - $debug errors  [on/off]            - Output only Error messages

<br>

### Onboard Sensors Commands
                    - sensor port [on/off]          - Enable/ Disable Power on External Ports
                    - $ot                           - View Onboard Temperature data (°C/°F)
                    - $oh                           - View Onboard Humidity data ( % )
                    - $oa                           - View onboard acceleration data ( g )
                    - $og                           - View Onboard Gyroscope data ( dps ) 
                    - $om                           - View Microcontroller Temperature (°C/°F)

<br>

### Dataverse Commands
                    - $dv server                                      - View Dataverse Server Address
                    - $dv set server [access password] [server url]   - Set a new Dataverse Server Address
                    - $dv port                                        - View Dataverse Server Port
                    - $dv set port [access password] [port]           - Set a new Dataverse Server Port
                    - $dv doi                                         - View Dataset Persistent ID
                    - $dv set doi [access password] [persistant ID]   - Set a new Dataset Persistent ID
                    - $dv id                                          - View Dataset ID
                    - $dv set ui [access password] [time in min]      - Set a new upload Interval in min
                    - $dv UI                                          - View Dataset Upload Interval
                    - $dv set id [access password] [id]               - Set a new Dataset ID
                    - $dv token [access password]                     - View Dataverse API TOKEN
                    - $dv set token [access password]                 - Set a new Dataverse API TOKEN

<br>

### BLE configuration
__________________________________________________________


GBRL command: ` $BLE `

<br>

**Setup ALWAYS ON**

GBRL command: ` $BLE `

<br>

**Setup BLE Connectivity Interval**

GBRL command: ` $BLE `


<br>
<br>

### WIFI configuration
__________________________________________________________


GBRL command: ` $BLE `

<br>

**Setup Network SSID**

GBRL command: ` $BLE `

<br>


**View current WIFI Network**

GBRL command: ` $BLE `

<br>


**Setup WIFI Password**

GBRL command: ` $BLE `

<br>

**View WIFI Password**

GBRL command: ` $BLE `

<br>
<br>

**Synchronize Internet Time**

GBRL command: ` $BLE `

<br>

### Upload measurements to a Data Repository
__________________________________________________________

GBRL command: ` $BLE `

<br>
<br>

### Concrete Specifications Configuration
__________________________________________________________

GBRL command: ` $BLE `

<br>

**Maturity Model Selection**

GBRL command: ` $BLE `

<br>
<br>

### Onboard Sensors
__________________________________________________________

view list of available sensors

GBRL command: ` $BLE `

<br>

**Motion Detection**

enable GBRL command: ` $BLE `

disable GBRL command: ` $BLE `


view most recent acceleration value (X,Y,Z) GBRL command: ` $BLE `

view most recent Tilt value (X,Y,Z) GBRL command: ` $BLE `

view temperature value GBRL command: ` $BLE `

<br>

**Onboard AHT20/ SHT31 Temperature**

enable GBRL command: ` $BLE `

disable GBRL command: ` $BLE `


view current Temperature GBRL command: ` $BLE `

<br>

**Onboard  AHT20/ SHT31  Humidity**

enable GBRL command: ` $BLE `

disable GBRL command: ` $BLE `


view current Humidity GBRL command: ` $BLE `


<br>

**Battery Level**

GBRL command: ` $BLE `

<br>
