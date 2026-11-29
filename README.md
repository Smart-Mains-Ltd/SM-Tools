# SM-Tools

Free Windows tools of Smart Mains for EtherCAT devices.

**[Download the latest versions](https://github.com/Smart-Mains-Ltd/SM-Tools/releases/latest)**

| Program | What it does |
|---|---|
| **SM CoE Bench** (`SM_CoE_Bench.exe`) | EtherCAT master tools in one window, for the bring-up and the check of an EtherCAT device: browse, read and write the CoE object dictionary, PDO mapping and live process data, emergencies; read and write the SII EEPROM; read the ESC registers; generate ESI and SII files; RTT terminal of the firmware over ST-LINK; a log of everything the master and the slaves reported. |
| **SM CoE Studio** (`SM_CoE_Studio.exe`) | Object dictionary projects: one model, many formats. Edit the objects with their descriptions and bits; import and export Excel, EtherCAT ESI (checked against the rules of the Conformance Test Tool), CANopen EDS, SII images, C tables for SOES and an object dictionary document (PDF / HTML). |

## Requirements

- Windows 10 or 11, 64 bit.
- SM CoE Bench talks to the bus through **[Npcap](https://npcap.com/#download)**: install it first.
  Writing the SII EEPROM and reading the ESC registers ask for administrator rights.
- The programs are single files: no installation. Windows may show a SmartScreen warning, because the files are not
  code-signed yet: click **More info**, then **Run anyway**. The SHA-256 of every file is in the release notes.

## License

Free to use and to pass on unchanged: see [LICENSE.txt](LICENSE.txt). The programs contain components of other
authors under their own licenses: see [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
EtherCAT® is a registered trademark and patented technology, licensed by Beckhoff Automation GmbH, Germany.

## Contact

Smart Mains Ltd., [www.smart-mains.com](https://www.smart-mains.com)
