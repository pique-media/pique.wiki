Visit the [protobuf github repo](https://github.com/google/protobuf) and follow the instructions contained in the README.

The simplest way to install the protocol compiler (protoc) is to download a pre-built binary on their [release page](https://github.com/google/protobuf/releases). 
Make sure to select the correct binary for your operating system and CPU architecture!

Once you've installed protoc, you should then be able to install both protobuf-java and protobuf-js. 
Note: Install version 3.x.x, as we will need to parse protobuf messages using javascript. Version 2.x.x does not support this.

Installing protobuf-java requires the use of maven, with which you should be familiar from the jPacman assignments. 
If you run into problems, it's likely due to file access permissions, as the compressed folder should contain everything 
you need apart from the protoc executable itself (you may have to copy this executable to a particular subfolder; maven 
will tell you which in the error logs).
