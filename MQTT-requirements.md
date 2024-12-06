* Authenticate MQTT clients
* Optional Anonymus access only for consumers
* Simplex Mode
  * Provider Access Patterns
    * PUB sm/osr/+/+
    * PUB sm/ssr/+/+
  * Subriber Access Patterns
    * SUB sm/osr/+/+
    * SUB sm/ssr/+/+
* Duplex Mode
  * Provider Access Patterns
    * PUB dm/osr/+/+/+
    * SUB dm/osr/+/+/+
  * Provider Access Patterns
    * PUB dm/osr/MAC/<clientId>/gga
    * SUB dm/osr/MAC/<clientId>/rtcm
    * PUB dm/osr/MAX/<clientId>/gga
    * SUB dm/osr/MAX/<clientId>/rtcm
    * PUB dm/osr/FKP/<clientId>/gga
    * SUB dm/osr/FKP/<clientId>/rtcm
    * PUB dm/osr/iMAX/<clientId>/gga
    * SUB dm/osr/iMAX/<clientId>/rtcm
    * PUB dm/osr/PRS/<clientId>/gga
    * SUB dm/osr/PRS/<clientId>/rtcm
    * PUB dm/osr/VRS/<clientId>/gga
    * SUB dm/osr/VRS/<clientId>/rtcm