![OSC-IS Architecture drawio](https://user-images.githubusercontent.com/61252446/235765486-34c2e6d4-d582-4d6c-bbba-e99d55a57da3.png)

Figure 1

In Figure 1 you can see the basic architecture diagram of the OSC-IS network that is currently implemented. This is a Hyperledger Fabric (HF) Network with only one channel. For an in deep documentation of the HF network architecture, see [HL Architecture](https://hyperledger-fabric.readthedocs.io/en/latest/network/network.html). Here we will provide a brief summary of this architecture and some of the reasons why we decided to implement this particular configuration up to this date. 

First of all, the OSC-IS network will hold only one channel in which the orderer and partner organizations will participate. Therefore, only one chaincode is necessary to rule all the possible transactions to the public ledger. The organizations are represented in this diagram by the colored triangles, which are painted upon the Chaincode's Channel box, meaning that all the orgs are subject to the rules stipulated there. The orderer org is represented by the green triangle and it is easily spotted by the subscripts and suffixes "Ord". 
