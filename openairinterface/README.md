# PCAP files from OpenAirInterface (OAI)


## Decoding PDCP-NR messages in Wireshark

The control plane (F1AP) is decoded correctly in Wireshark. However, the user plane (GTP-U) needs some tweaks:
1. Click on a UDP packet (port 2152 or 2153 for OAI), select `Decode as`, and enter `udp.port,2153,GTP,GTP` (or 2152).
2. Click on the GTP(-U) packet, select `Protocol preferences>GRPS Tunneling Protocol>Dissect T-PDU as`, and choose `PDCP-NR`.
3. Click on the GTP(-U) packet, select `Protocol preferences>GRPS Tunneling Protocol>GTP PDCP-NR keys`, and add two entries:
    - Set `Dst IP Address` to the IP address of the gNB-CU (first entry) and the gNB-DU (second entry)
    - Set `TEID` to `*`
    - Set `Direction` to `UL` for the gNB-CU (first entry) and to `DL` for the gNB-DU (second entry)
    - Set `SDAP header` and `MAC-I` as `NOT present`
    - Set `Plane` to `User plane`
    - Set `PDCP SN length` to `12 bits`
    - Set `ROHC compression` to `NOT compressed`
    - Set `ROHC profile` to `Uncompressed (0)`
    - Set `UE Id` and `RB ID` to `1`

Note that you might need to follow the same procedure with the file `NGAP_Registration_Procedure_CP_and_UP.pcap` for the UP (between the UE and the external data network).


## Decoding security protected NAS 5GS messages with 5G-EA0

By default, security protected NAS 5GS messages are displayed as encrypted even if they use the 5G-EA0 (NULL) algorithm.
To show the contents of such messages, click on a NAS-5GS packet, select `Protocol Preferences>Non-Access-Stratum 5GS (NAS)PDU` and check `Try to detect and decode 5G-EA0 ciphered messages`.


## Configuring protocol preferences

To open the protocol configuration settings, go to `Edit>Preferences>Protocols` and select the corresponding protocol.

For `NR RRC`, you can check `Show NAS PDU in root packet details` and `Try to reassemble DCCH segmented messages`.

For `PDCP-NR`, you can check `Show unciphered Signalling-Plane data as RRC`, `Attempt to decipher Signalling (RRC) SDUs`, `Attempt to decipher User-plane (IP) SDUs`, and `Attempt to check integrity calculation` (and possibly other settings if necessary).

You can also configure `MAC-NR` and `RLC-NR`, but the provided pcap(ng) files do not include these protocols. This might be needed if you follow the [instructions for 
analysing MAC PDUs](https://gitlab.eurecom.fr/oai/openairinterface5g/-/blob/develop/common/utils/T/DOC/T/wireshark.md) from the [official OAI repository](https://gitlab.eurecom.fr/oai/openairinterface5g).


## Resolving IP addresses

If you use the configuration from the [Master Thesis Repository](https://github.com/jzelenjak/master-thesis-repository/tree/main/openairinterface), you can add the following entries to your `/etc/hosts` file to map the IP addresses of the entities to their names:


```
# UE
192.168.80.128  ue 

# gNodeB (full)
#192.168.70.129 gnb     # gnb_core_net
#192.168.80.129 gnb     # gnb_radio_net
#192.168.70.156 gnb     # or gnb_cu (used in NGAP_Registration_Procedure_CP_and_UP.pcap)

# gNodeB (split)
192.168.60.229  gnb_du  # split_net
192.168.80.129  gnb_du  # radio_net
192.168.60.129  gnb_cu  # split_net
192.168.70.129  gnb_cu  # core_net

# Core Network
192.168.70.131  mysql
192.168.70.139  ims
192.168.70.136  oai-udr
192.168.70.137  oai-udm
192.168.70.138  oai-ausf
192.168.70.130  oai-nrf
192.168.70.132  oai-amf
192.168.70.133  oai-smf
192.168.70.134  oai-upf
192.168.70.135  oai-ext-dn
```

If you use a different configuration, change the IP addresses to the ones in your configuration.


## Other notes

We provide multiple pcap(ng) files for the UE registration procedure, captured from `split_net` (F1AP) and `core_net` (NGAP) networks:
- The files `F1AP_Registration_Procedure_CP_and_UP.pcap` and `NGAP_Registration_Procedure_CP_and_UP.pcap` contain the UE registration procedure, including the UP data.
- The files `F1AP_Registration_Procedure.pcapng` and `NGAP_Registration_Procedure.pcapng` contain the UE registration procedure without the UP data.
- The file `F1AP_Setup_and_Registration_Procedure.pcapng` contains both the F1 setup and the UE registration procedure without the UP data.
