### Build Docker Image ###

```bash
docker build -f docker/Dockerfile --target my5grantester --tag my5grantester:latest .
```
[OPTIONAL] By defalut ubuntu focal is used as base image. We can also pass BASE_IMAGE as argument - <br/> e.g. to build with ubuntu jammy 
```bash
docker build --build-arg BASE_IMAGE=ubuntu:jammy -f docker/Dockerfile --target my5grantester --tag my5grantester:latest .
```
### Running Tester ###
- Set your configurations in docker-compose.yaml as show below:
 
   * NGAP_REMOTE_ADDR: AMF IP address. This information is part of N2 endpoint
   * NGAP_LOCAL_ADDR: IP and Port for N2 interface for NG-RAN. NG-RAN will use IP and Port to communicates with AMF and receive NAS/NGAP packets from AMF via SCTP socket. It's usually your machine's ip. Change depending on your environment.
   * GTPU_LOCAL_ADDR: IP and Port for N3 interface for NG-RAN. NG-RAN will use IP and Port to communicates with UPF and receive GTP packets from UPF via UDP socket. It's usually your machine's ip. Change depending on your environment.
   * MCC: the MCC part of IMSI information for the UE and GNB configuration. It is necessary synchronization between information present in AMF configuration and the value set here.
   * MNC: the MNC part of IMSI information for the UE and GNB configuration. It is necessary synchronization between information present in AMF configuration and the value set here.
   * TAC: Tracking area code. It is necessary synchronization between information present in AMF configuration and the value set here.
   * GNBID: GNB Identifier. The default value will work in the most of the cases.
   * SST_GNB: The list of slices supported by this gNB by tracking area. It's usually the slice (SST) that you will want to connect in the 5G Core
   * SST_UE: refers information about PDU Session. In this case, specifies the slice (SST) for the PDU Session.
   * SD: refers information about PDU Session and the list of slices supported by GNB. In this case, specifies the slice SD information
   * MSIN: MSIN number of the UE and it is part of IMSI information.
   * OPC: Operator Code Value. The key must be the same set in web ui of 5GC for UE. This field is used for authentication of UE.
   * KEY: Permanent Subscription Key. The key must be the same set in web ui of 5GC for UE. This field is used for authentication of UE. Currently the my5GTester only supports 5G-AKA authentication method.
   * AMF: Authentication Management Field (AMF). This field is used for authentication of UE.
   * SQN: Sequence Number. The default value will work in the basics case, e.g, registration of UE. If you want to trigger resynchronization of sqn in authentication process with 5GC, try to change this value.
   * DNN: refers information about PDU Session. In this case, specifies the data network for the PDU Session.
   * NUM_UE: number of simulate UEs 
  
- Make sure you have set up core-network already since we will reuse docker network


```bash
docker-compose -f docker/docker-compose.yaml up -d
```

- Check the logs of my5grantester:

```
docker logs my5G-RANTester
```