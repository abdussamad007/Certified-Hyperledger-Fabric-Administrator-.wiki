Diagnostics and Troubleshooting – 15%

[Logging Control](https://hyperledger-fabric.readthedocs.io/en/release-1.3/logging-control.html)

[Peer logging](https://hyperledger-fabric.readthedocs.io/en/release-1.3/commands/peerlogging.html)

[CA Logging](https://hyperledger-fabric.readthedocs.io/en/release-1.3/write_first_app.html?highlight=certificate%20authority%20logs)

**Ordering log**

docker logs -f orderer.example.com

****Chaincode log

If you deploy the chaincode in net mode then each peer starts up a docker container that is named something like <networkId>-<peer enroll id>-<chaincode Id> .You can view all the docker containers started up on a peer by using the command docker ps, and view the content of a log by using the command docker logs <container id (get this from the previous command)>