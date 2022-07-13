Recommendation: check the [configuration](https://github.com/my5G/my5G-RANTester/wiki/Configuration) to setting the configuration file according with your environment

Make also sure that you are in directory **my5G-RANTester/cmd**, then run the most basic test (can be necessary the execution with sudo privellege):

```
./app ue
```

Recommendation: Start Wireshark to capture any traffic with ngap || sctp || nas || pfcp || icmp || gtp and visualize procedures for registration of UE.

If registration of UE and PDU session request is successful then you can visualize an interface in your host with name "uetun1". Then check connectivity of UE with internet as show below:

```
ping google.com -I uetun1
```

## More information
   
If my5G-RANTester was successfully installed, you may find useful take a look in the [USAGE](https://github.com/my5G/my5G-RANTester/wiki/Usage) manual that also presents several examples.

Please review the [CONTRIBUTION](https://github.com/my5G/template/blob/main/CONTRIBUTING.md) guide for information on how to get started contributing to the project.


If you found problems during the installation or during the checking, you may find a solution in the [TROUBLESHOOTING](https://github.com/my5G/my5G-RANTester/wiki/Troubleshooting) document.


If you do not have a 5G core for testing, you can easily deploy and run the [my5G-core](https://github.com/my5G/my5G-core).