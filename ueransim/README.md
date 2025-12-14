# PCAP files from UERANSIM


## Decoding NR RRC messages in Wireshark

RRC messages are encapsulated in RLS PDU. RLS (Radio Link Simulation) is a protocol designed by [UERANSIM](https://github.com/aligungr/UERANSIM).

RLS PDU can contain:

1. RLS control messages
2. IPv4 data packets
3. RRC messages

For more information, see [this post](https://github.com/aligungr/UERANSIM/issues/275).

To decode RRC messages, you need a Wireshark dissector. Luckily, it has already been written: [nextmn/RLS-wireshark-dissector](https://github.com/nextmn/RLS-wireshark-dissector). Follow the installation instructions.

Inside a pcap(ng) file, click on a UDP packet, select `Decode as`, and enter `udp.port,4997,RLS,RLS`.


## Capturing UE attach messages in Wireshark

For the instructions on how to set up and run UERANSIM with free5GC, you can use [this guide](https://github.com/jzelenjak/master-thesis-repository/blob/main/ueransim/free5gc-compose/README.md).

To capture the UE registration procedure:

1. Stop the UE container: `docker compose down ue`
2. Start Wireshark capture on `br-free5gc` interface
3. Start the UE container: `docker compose up -d ue`
4. If the UE container is a dummy container (i.e. does not start the UE process):
    - Enter the UE container: `docker exec -it ue bash`
    - Run `./nr-ue -c config/uecfg.yaml`

In a separate terminal tab:

1. Attach to the UE container: `docker exec -it ue bash`
2. Ping some website on the Internet: `ping -I uesimtun0 google.com -c 1`
   (use `ip addr` to check the name of the tunnel interface)
3. Deregister the UE: `./nr-cli imsi-208930000000001 --exec "deregister switch-off"` (see also [this post](https://github.com/aligungr/UERANSIM/discussions/738))

Now you can stop the Wireshark capture.
To filter out the relevant packets, you can use the following display filter: `nr-rrc or nas-5gs or icmp or ngap`.
While I was able to capture NAS Deregistration Request message, I was not able to capture NAS Deregistration accept message.

You can export the displayed packets in `File>Export specified packets`.
Check "Displayed" (instead of "Captured"). If you want, you can choose `pcap` instead of `pcapng` as the export option.


## Decoding security protected NAS 5GS messages with 5G-EA0

By default, security protected NAS 5GS messages are displayed as encrypted even if they use the 5G-EA0 (NULL) algorithm.
To show the contents of such messages, click on a NAS-5GS packet, select `Protocol Preferences>Non-Access-Stratum 5GS (NAS)PDU` and check `Try to detect and decode 5G-EA0 ciphered messages`.


## Other notes

We provide two pcapng files for the UE registration procedure:

- The file `Registration_Procedure.pcapng` contains the messages between the UE, the gNB, and the AMF.
- The file `Registration_Procedure_Full.pcapng` contains a lot of packets, most of which are (probably) not necessary for understanding the UE registration procedure.
We keep this file so that the HTTP/2 packets from the core network are properly decoded.

To get the relevant messages from `Registration_Procedure_Full.pcapng`, you can use the following display filter:
```
nr-rrc or nas-5gs or icmp or ngap
```

If you also want to include the PFCP messages between the SMF and the UPF, use the following display filter:
```
nr-rrc or nas-5gs or icmp or ngap or pfcp
```

In the [images/](./images/) directory, we include some screenshots of the decoded messages from the provided pcap(ng) files.
