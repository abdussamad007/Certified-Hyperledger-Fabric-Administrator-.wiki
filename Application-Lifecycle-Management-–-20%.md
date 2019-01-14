### **Application Lifecycle Management – 20%**
Topic covered under this are - 
* Install and Instantiate chaincode package
* Configure endorsement policy
* Define collection policy for private data
* Modify or upgrade chaincode

### What is Chaincode?

Chaincode is software that encapsulates the business logic and transactional instructions for creating and modifying assets in the ledger. Chaincode can be written in different languages, and IBM® Blockchain Platform supports Go and Node.js chaincode. A chaincode runs in a Docker container that is associated with any peer that needs to interact with it.

Chaincode is installed on a peer, then instantiated on a channel. **All members that want to submit transactions or read data by using a chaincode need to install the chaincode on their peer.** A chaincode is defined by its name and version. Both the name and version of the installed chaincode need to be consistent across the peers on a channel.

After chaincode is installed on the peers, a single network member instantiates the chaincode on the channel. The network member needs to have joined the channel in order to perform this action. Instantiation will input the initial data used by the chaincode, and then start the chaincode containers on peers joined to the channel with the chaincode installed. The peers can then use the running containers to transact. **Note that only one network member needs to instantiate a chaincode.** If a peer with a chaincode installed joins a channel where it has already been instantiated, the chaincode container will start automatically.

The combination of installation and instantiation is a powerful feature because it allows for a peer to use a single chaincode across many channels. Peers may want to join multiple channels that use the same chaincode, but with different sets of network members able to access the data. A peer can the install the chaincode once, and then use the same chaincode container on any channel where it has been instantiated. This lightweight approach saves compute and storage space, and helps you scale your network.

**Installing a chaincode**

You must install the chaincode on every peer that will run this chaincode. Complete the following steps to install a chaincode:

The _peer chaincode_ command allows administrators to perform chaincode related operations on a peer, such as installing, instantiating, invoking, packaging, querying, and upgrading chaincode.

The peer chaincode command has the following subcommands:

* install
* instantiate
* invoke
* list
* package
* query
* signpackage
* upgrade

The different subcommand options (install, instantiate…) relate to the different chaincode operations that are relevant to a peer. For example, use the _**peer chaincode install**_ subcommand option to install a chaincode on a peer, or the **_peer chaincode query_** subcommand option to query a chaincode for the current value on a peer’s ledger.

Each peer chaincode subcommand is described together with its options in its own section in this topic.

_**Flags**_

Each _**peer chaincode**_ subcommand has both a set of _**flags **_specific to an individual subcommand, as well as a set of global flags that relate to all _**peer chaincode**_ subcommands. Not all subcommands would use these flags. For instance, the query subcommand does not need the --orderer flag.

The individual flags are described with the relevant subcommand. The global flags are

* _**--cafile <string>**_

Path to file containing PEM-encoded trusted certificate(s) for the ordering endpoint

* _**--certfile <string>**_

Path to file containing PEM-encoded X509 public key to use for mutual TLS communication with the orderer endpoint

* _**--keyfile <string>**_

Path to file containing PEM-encoded private key to use for mutual TLS communication with the orderer endpoint

* _**-o or --orderer <string>**_

Ordering service endpoint specifed as <hostname or IP address>:<port>

* _**--ordererTLSHostnameOverride <string>**_

The hostname override to use when validating the TLS connection to the orderer

* _**--tls**_

Use TLS when communicating with the orderer endpoint

* _**--transient <string>**_

Transient map of arguments in JSON encoding

* _**--logging-level <string>**_

Default logging level and overrides, see core.yaml for full syntax

### **peer chaincode install**

Package the specified chaincode into a deployment spec and save it on the peer's path.

Usage:

  peer chaincode install [flags]

Flags:

      --connectionProfile string       Connection profile that provides the necessary connection information for the 

network. Note: currently only supported for providing peer connection information
 
 -c, --ctor string                    Constructor message for the chaincode in JSON format (default "{}")
 
 -h, --help                           help for install

  -l, --lang string                    Language the chaincode is written in (default "golang")

  -n, --name string                    Name of the chaincode
 
 -p, --path string                    Path to chaincode
  
    --peerAddresses stringArray      The addresses of the peers to connect to
 
     --tlsRootCertFiles stringArray   If TLS is enabled, the paths to the TLS root cert files of the peers to connect to. 

The order and number of certs specified should match the --peerAddresses flag
  
-v, --version string                 Version of the chaincode specified in install/instantiate/upgrade commands

Global Flags:
 
     --cafile string                       Path to file containing PEM-encoded trusted certificate(s) for the ordering 

endpoint
     
 --certfile string                     Path to file containing PEM-encoded X509 public key to use for mutual TLS 

communication with the orderer endpoint
     
 --clientauth                          Use mutual TLS when communicating with the orderer endpoint
    
  --connTimeout duration                Timeout for client to connect (default 3s)
   
   --keyfile string                      Path to file containing PEM-encoded private key to use for mutual TLS 

communication with the orderer endpoint
      
--logging-level string                Default logging level and overrides, see core.yaml for full syntax
 
 -o, --orderer string                      Ordering service endpoint
 
     --ordererTLSHostnameOverride string   The hostname override to use when validating the TLS connection to the orderer.
   
   --tls                                 Use TLS when communicating with the orderer endpoint
   
   --transient string                    Transient map of arguments in JSON encoding

### **peer chaincode instantiate**

Deploy the specified chaincode to the network.

Usage:
 
 peer chaincode instantiate [flags]

Flags:
  
-C, --channelID string               The channel on which this command should be executed
   
   --collections-config string      The fully qualified path to the collection JSON file including the file name
    
  --connectionProfile string       Connection profile that provides the necessary connection information for the network. 

Note: currently only supported for providing peer connection information
 
 -c, --ctor string                    Constructor message for the chaincode in JSON format (default "{}")
 
 -E, --escc string                    The name of the endorsement system chaincode to be used for this chaincode
 
 -h, --help                           help for instantiate
 
 -l, --lang string                    Language the chaincode is written in (default "golang")
 
 -n, --name string                    Name of the chaincode
 
     --peerAddresses stringArray      The addresses of the peers to connect to
 
 -P, --policy string                  The endorsement policy associated to this chaincode

      --tlsRootCertFiles stringArray   If TLS is enabled, the paths to the TLS root cert files of the peers to connect to. 

The order and number of certs specified should match the --peerAddresses flag
  
-v, --version string                 Version of the chaincode specified in install/instantiate/upgrade commands
 
 -V, --vscc string                    The name of the verification system chaincode to be used for this chaincode

Global Flags:
  
    --cafile string                       Path to file containing PEM-encoded trusted certificate(s) for the ordering 

endpoint
   
   --certfile string                     Path to file containing PEM-encoded X509 public key to use for mutual TLS 

communication with the orderer endpoint

      --clientauth                          Use mutual TLS when communicating with the orderer endpoint

      --connTimeout duration                Timeout for client to connect (default 3s)

      --keyfile string                      Path to file containing PEM-encoded private key to use for mutual TLS 

communication with the orderer endpoint

      --logging-level string                Default logging level and overrides, see core.yaml for full syntax

  -o, --orderer string                      Ordering service endpoint

      --ordererTLSHostnameOverride string   The hostname override to use when validating the TLS connection to the 

orderer.

      --tls                                 Use TLS when communicating with the orderer endpoint

      --transient string                    Transient map of arguments in JSON encoding

### **peer chaincode invoke**

Invoke the specified chaincode. It will try to commit the endorsed transaction to the network.

Usage:
  
peer chaincode invoke [flags]

Flags:

  -C, --channelID string               The channel on which this command should be executed

      --connectionProfile string       Connection profile that provides the necessary connection information for the 

network. Note: currently only supported for providing peer connection information

  -c, --ctor string                    Constructor message for the chaincode in JSON format (default "{}")

  -h, --help                           help for invoke

  -n, --name string                    Name of the chaincode

      --peerAddresses stringArray      The addresses of the peers to connect to

      --tlsRootCertFiles stringArray   If TLS is enabled, the paths to the TLS root cert files of the peers to connect to. 

The order and number of certs specified should match the --peerAddresses flag

      --waitForEvent                   Whether to wait for the event from each peer's deliver filtered service signifying 

that the 'invoke' transaction has been committed successfully

      --waitForEventTimeout duration   Time to wait for the event from each peer's deliver filtered service signifying 

that the 'invoke' transaction has been committed successfully (default 30s)

Global Flags:

      --cafile string                       Path to file containing PEM-encoded trusted certificate(s) for the ordering 

endpoint

      --certfile string                     Path to file containing PEM-encoded X509 public key to use for mutual TLS 

communication with the orderer endpoint

      --clientauth                          Use mutual TLS when communicating with the orderer endpoint

      --connTimeout duration                Timeout for client to connect (default 3s)

      --keyfile string                      Path to file containing PEM-encoded private key to use for mutual TLS 

communication with the orderer endpoint

      --logging-level string                Default logging level and overrides, see core.yaml for full syntax

  -o, --orderer string                      Ordering service endpoint

      --ordererTLSHostnameOverride string   The hostname override to use when validating the TLS connection to the 

orderer.

      --tls                                 Use TLS when communicating with the orderer endpoint

      --transient string                    Transient map of arguments in JSON encoding

### **peer chaincode list**

Get the instantiated chaincodes in the channel if specify channel, or get installed chaincodes on the peer

Usage:
 
 peer chaincode list [flags]

Flags:
 
 -C, --channelID string               The channel on which this command should be executed
    
  --connectionProfile string       Connection profile that provides the necessary connection information for the network. 

Note: currently only supported for providing peer connection information
  
-h, --help                           help for list
    
  --installed                      Get the installed chaincodes on a peer
    
  --instantiated                   Get the instantiated chaincodes on a channel
    
  --peerAddresses stringArray      The addresses of the peers to connect to
     
 --tlsRootCertFiles stringArray   If TLS is enabled, the paths to the TLS root cert files of the peers to connect to. The 

order and number of certs specified should match the --peerAddresses flag

Global Flags:

      --cafile string                       Path to file containing PEM-encoded trusted certificate(s) for the ordering 

endpoint

      --certfile string                     Path to file containing PEM-encoded X509 public key to use for mutual TLS 

communication with the orderer endpoint

      --clientauth                          Use mutual TLS when communicating with the orderer endpoint

      --connTimeout duration                Timeout for client to connect (default 3s)

      --keyfile string                      Path to file containing PEM-encoded private key to use for mutual TLS 

communication with the orderer endpoint

      --logging-level string                Default logging level and overrides, see core.yaml for full syntax

  -o, --orderer string                      Ordering service endpoint

      --ordererTLSHostnameOverride string   The hostname override to use when validating the TLS connection to the 

orderer.

      --tls                                 Use TLS when communicating with the orderer endpoint

      --transient string                    Transient map of arguments in JSON encoding

### **peer chaincode package**

Package the specified chaincode into a deployment spec.

Usage:
 
 peer chaincode package [flags]

Flags:

  -s, --cc-package                  create CC deployment spec for owner endorsements instead of raw CC deployment spec

  -c, --ctor string                 Constructor message for the chaincode in JSON format (default "{}")

  -h, --help                        help for package

  -i, --instantiate-policy string   instantiation policy for the chaincode

  -l, --lang string                 Language the chaincode is written in (default "golang")

  -n, --name string                 Name of the chaincode

  -p, --path string                 Path to chaincode

  -S, --sign                        if creating CC deployment spec package for owner endorsements, also sign it with local 

MSP

  -v, --version string              Version of the chaincode specified in install/instantiate/upgrade commands

Global Flags:

      --cafile string                       Path to file containing PEM-encoded trusted certificate(s) for the ordering 

endpoint

      --certfile string                     Path to file containing PEM-encoded X509 public key to use for mutual TLS 

communication with the orderer endpoint

      --clientauth                          Use mutual TLS when communicating with the orderer endpoint

      --connTimeout duration                Timeout for client to connect (default 3s)

      --keyfile string                      Path to file containing PEM-encoded private key to use for mutual TLS 

communication with the orderer endpoint

      --logging-level string                Default logging level and overrides, see core.yaml for full syntax

  -o, --orderer string                      Ordering service endpoint

      --ordererTLSHostnameOverride string   The hostname override to use when validating the TLS connection to the 

orderer.

      --tls                                 Use TLS when communicating with the orderer endpoint

      --transient string                    Transient map of arguments in JSON encoding

### **peer chaincode query**

Get endorsed result of chaincode function call and print it. It won't generate transaction.

Usage:
 
 peer chaincode query [flags]

Flags:

  -C, --channelID string               The channel on which this command should be executed

      --connectionProfile string       Connection profile that provides the necessary connection information for the 

network. Note: currently only supported for providing peer connection information

  -c, --ctor string                    Constructor message for the chaincode in JSON format (default "{}")

  -h, --help                           help for query

  -x, --hex                            If true, output the query value byte array in hexadecimal. Incompatible with --raw

  -n, --name string                    Name of the chaincode

      --peerAddresses stringArray      The addresses of the peers to connect to

  -r, --raw                            If true, output the query value as raw bytes, otherwise format as a printable 

string

      --tlsRootCertFiles stringArray   If TLS is enabled, the paths to the TLS root cert files of the peers to connect to. 

The order and number of certs specified should match the --peerAddresses flag

Global Flags:

      --cafile string                       Path to file containing PEM-encoded trusted certificate(s) for the ordering 

endpoint

      --certfile string                     Path to file containing PEM-encoded X509 public key to use for mutual TLS 

communication with the orderer endpoint

      --clientauth                          Use mutual TLS when communicating with the orderer endpoint

      --connTimeout duration                Timeout for client to connect (default 3s)

      --keyfile string                      Path to file containing PEM-encoded private key to use for mutual TLS 

communication with the orderer endpoint

      --logging-level string                Default logging level and overrides, see core.yaml for full syntax

  -o, --orderer string                      Ordering service endpoint

      --ordererTLSHostnameOverride string   The hostname override to use when validating the TLS connection to the 

orderer.

      --tls                                 Use TLS when communicating with the orderer endpoint

      --transient string                    Transient map of arguments in JSON encoding

### **peer chaincode signpackage**

Sign the specified chaincode package

Usage:

  peer chaincode signpackage [flags]

Flags:
 
 -h, --help   help for signpackage

Global Flags:
      
--cafile string                       Path to file containing PEM-encoded trusted certificate(s) for the ordering endpoint
    
  --certfile string                     Path to file containing PEM-encoded X509 public key to use for mutual TLS 

communication with the orderer endpoint

      --clientauth                          Use mutual TLS when communicating with the orderer endpoint

      --connTimeout duration                Timeout for client to connect (default 3s)

      --keyfile string                      Path to file containing PEM-encoded private key to use for mutual TLS 

communication with the orderer endpoint

      --logging-level string                Default logging level and overrides, see core.yaml for full syntax

  -o, --orderer string                      Ordering service endpoint

      --ordererTLSHostnameOverride string   The hostname override to use when validating the TLS connection to the 

orderer.

      --tls                                 Use TLS when communicating with the orderer endpoint

      --transient string                    Transient map of arguments in JSON encoding

### **peer chaincode upgrade'**

Upgrade an existing chaincode with the specified one. The new chaincode will immediately replace the existing chaincode 

upon the transaction committed.

Usage:

  peer chaincode upgrade [flags]

Flags:

  -C, --channelID string               The channel on which this command should be executed

      --collections-config string      The fully qualified path to the collection JSON file including the file name

      --connectionProfile string       Connection profile that provides the necessary connection information for the 

network. Note: currently only supported for providing peer connection information

  -c, --ctor string                    Constructor message for the chaincode in JSON format (default "{}")

  -E, --escc string                    The name of the endorsement system chaincode to be used for this chaincode

  -h, --help                           help for upgrade

  -l, --lang string                    Language the chaincode is written in (default "golang")

  -n, --name string                    Name of the chaincode

  -p, --path string                    Path to chaincode

      --peerAddresses stringArray      The addresses of the peers to connect to

  -P, --policy string                  The endorsement policy associated to this chaincode

      --tlsRootCertFiles stringArray   If TLS is enabled, the paths to the TLS root cert files of the peers to connect to. 

The order and number of certs specified should match the --peerAddresses flag

  -v, --version string                 Version of the chaincode specified in install/instantiate/upgrade commands

  -V, --vscc string                    The name of the verification system chaincode to be used for this chaincode

Global Flags:

      --cafile string                       Path to file containing PEM-encoded trusted certificate(s) for the ordering 

endpoint

      --certfile string                     Path to file containing PEM-encoded X509 public key to use for mutual TLS 

communication with the orderer endpoint

      --clientauth                          Use mutual TLS when communicating with the orderer endpoint

      --connTimeout duration                Timeout for client to connect (default 3s)

      --keyfile string                      Path to file containing PEM-encoded private key to use for mutual TLS 

communication with the orderer endpoint

      --logging-level string                Default logging level and overrides, see core.yaml for full syntax

  -o, --orderer string                      Ordering service endpoint

      --ordererTLSHostnameOverride string   The hostname override to use when validating the TLS connection to the 

orderer.

      --tls                                 Use TLS when communicating with the orderer endpoint

      --transient string                    Transient map of arguments in JSON encoding

### **Example Usage**

## **peer chaincode instantiate examples**

Here are some examples of the _peer chaincode instantiate_ command, which instantiates the chaincode named **mycc **at version **1.0** on channel **mychannel**:

* Using the **--tls** and **--cafile** global flags to instantiate the chaincode in a network with TLS enabled:

export 

ORDERER_CA=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/ordererOrganizations/example.com/orderers/orderer.exa

mple.com/msp/tlscacerts/tlsca.example.com-cert.pem

peer chaincode instantiate -o orderer.example.com:7050 --tls --cafile $ORDERER_CA -C mychannel -n mycc -v 1.0 -c '{"Args":

["init","a","100","b","200"]}' -P "AND ('Org1MSP.peer','Org2MSP.peer')"

2018-02-22 16:33:53.324 UTC [chaincodeCmd] checkChaincodeCmdParams -> INFO 001 Using default escc

2018-02-22 16:33:53.324 UTC [chaincodeCmd] checkChaincodeCmdParams -> INFO 002 Using default vscc

2018-02-22 16:34:08.698 UTC [main] main -> INFO 003 Exiting.....

* Using only the command-specific options to instantiate the chaincode in a network with TLS disabled:

peer chaincode instantiate -o orderer.example.com:7050 -C mychannel -n mycc -v 1.0 -c '{"Args":

["init","a","100","b","200"]}' -P "AND ('Org1MSP.peer','Org2MSP.peer')"


2018-02-22 16:34:09.324 UTC [chaincodeCmd] checkChaincodeCmdParams -> INFO 001 Using default escc

2018-02-22 16:34:09.324 UTC [chaincodeCmd] checkChaincodeCmdParams -> INFO 002 Using default vscc

2018-02-22 16:34:24.698 UTC [main] main -> INFO 003 Exiting.....

[peer chaincode invoke example](https://hyperledger-fabric.readthedocs.io/en/release-1.3/commands/peerchaincode.html#peer-chaincode-invoke-example)

[peer chaincode list example](https://hyperledger-fabric.readthedocs.io/en/release-1.3/commands/peerchaincode.html#peer-chaincode-list-example)

[peer chaincode package example](https://hyperledger-fabric.readthedocs.io/en/release-1.3/commands/peerchaincode.html#peer-chaincode-package-example)

[peer chaincode query example](https://hyperledger-fabric.readthedocs.io/en/release-1.3/commands/peerchaincode.html#peer-chaincode-query-example)

[peer chaincode signpackage example](https://hyperledger-fabric.readthedocs.io/en/release-1.3/commands/peerchaincode.html#peer-chaincode-signpackage-example)

[peer chaincode upgrade example](https://hyperledger-fabric.readthedocs.io/en/release-1.3/commands/peerchaincode.html#peer-chaincode-upgrade-example)



**Instantiate a chaincode**

After a chaincode is installed onto the file system of every peer that joins a channel, the chaincode must then be instantiated on the channel so that peers can interact with the ledger via the chaincode container. The instantiation performs any necessary initialization of the chaincode. This will often involve setting the key value pairs that comprise a chaincode's initial world state.

You need to have **Operator or Writer** authority on the channel to instantiate the chaincode. The chaincode that has the same name and version on different peers needs to be instantiated only once to deploy the chaincode container.

**Specifying chaincode endorsement policies**

You can use endorsement policies to specify which set of peers need to validate a new transaction. For example, an endorsement policy can specify that a transaction will be added to the ledger only if a majority of the members on the channel endorse the transaction.

The endorsement policy is set when a chaincode is instantiated on a channel. The organization that instantiates the chaincode can select from among the channel members who have installed the chaincode to become validators, and sets the endorsement policy for all channel members.

Endorsement policies are not updated automatically when new organizations join the channel and install the chaincode. For example, if the policy requires two of five organizations to endorse a transaction, the policy will not be updated to require two out of six organizations when a new organization joins the channel. Instead, the new organization will not be listed on the policy, and they will not be able to endorse transactions. You can add a new organization to an endorsement policy by updating the relevant chaincode.

**Define collection policy for private data**

A collection definition contains one or more collections, each having a policy definition listing the organizations in the collection, as well as properties used to control dissemination of private data at endorsement time and, optionally, whether the data will be purged.

The collection definition gets deployed to the channel at the time of chaincode instantiation (or upgrade). If using the peer CLI to instantiate the chaincode, the collection definition file is passed to the chaincode instantiation using the -_-collections-config flag._

**Updating or upgrading a chaincode**

You can update a chaincode to change the chaincode's programming while maintaining its relationship to the assets on the ledger. Because of the installation and instantiation combination, you need to update the chaincode on all peers that are on the channel with this chaincode.

