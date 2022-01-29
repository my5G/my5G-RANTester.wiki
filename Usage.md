We have now different types of test for testing some kinds of behaviors from Core, that are show below.

Keep attention about imsi because some tests was automatized(load-tests) and will not permit change. If you are using free5gcore you can use script in /dev/includes_ues.sh to added imsi and other information by webconsole. As show below:
```
   ./included_ues.sh <number of UEs that you want to test in load tests>  
```

- Load-test with UEs in queue*:
    - You can use the command to test with number of UEs:
            ```
              ./app load-test -n <number of UEs that you want to test in load tests>
            ```

    - For example for testing with 3 UEs:
            ```
              ./app load-test -n 3
            ```

     - If registration of UEs are successful so you can test connectivity of UEs with internet as show below:
          ```
            ping google.com -I uetun1
            ping google.com -I uetun2
            ping google.com -I uetun3
          ```

- Test with an UE and a GNB:
    - You can use command to test:
             ``` ./app ue ```
    - Configurations in config/config.yml.
    - If registration of UE is successful so you can visualize an interface in your host with name "uetun1". Then check connectivity of UE with internet as show below:
    ```
      ping google.com -I uetun1
           
    ```

 - Functional and Robustness tests:

## Additional comments


For tests with * the imsi UEs was automatized and you have to include them in web UI of test core as show below.

Example: if you want to test 10 UEs you have to included imsi UE range to 2089300000001 from 2089300000010 in web UI. You can change other values in config/config.yml for example opc,k as you interest and used them in testing but imsi and hplmn will follow the range above.
[[https://github.com/my5G/my5G-RANTester/blob/master/docs/media/img/ues10.png|10 UEs]]
  
Example: if you want to test 2 UEs you have to include imsi 2089300000001 and 2089300000002 in web UI of test core.
[[https://github.com/my5G/my5G-RANTester/blob/master/docs/media/img/ue_configuration.png|UE configuration]]