**IP LAB EXPERIMENT - 10**

For each of the following steps, describe your results, give the syntax of the command you used and where appropriate, the output produced. Include screen captures as needed in your output. Be sure to label your results carefully, organize your results in the order of steps as given here and answer each question in your report.

PART 1:
construct an asynchronous communication (chat box session) between the clients client1 & client 2.
I have deployed two scripts client.py receives data when the invitation is accepted by server.py, which serves data by delivering the invitation to client.
Following acceptance of the invitation, messages are exchanged between the server and client.

A server script performs a sequence of functions such as socket(),bind(),listen() and accept () to communicate with client.

1. Socket () - creates new socket using address family, socket type and protocol.

2.bind() - bind the socket to the given address(hostname and port number pair)

3.listen() - enables a server to accept connections from the clients.

4.accept() - waits and accepts the connection request from the clients.

A client script performs socket() and connect() to communicate with server. The description of each function used in the server script is given below:

5.socket() - creates a socket using the address family, socket type and protocol.
6.connect() - connnects to a server socket at address.

**SERVER.PY**

![server wo encpy](https://github.com/aakashraajkumar/Socket-programming/assets/73184652/00f03f80-3bc9-4c05-b0e1-84d0276b49ec)

**CLIENT.PY**

![client wo encpy](https://github.com/aakashraajkumar/Socket-programming/assets/73184652/656ccc40-6fc0-40aa-8a5a-604facc8f918)

**OUTPUT**

![OUTPUT SS](https://github.com/aakashraajkumar/Socket-programming/assets/73184652/34ae7699-dbc6-42b3-bf1c-836a40dfd5a7)

**Run a wireshark/TCP dump at the SPAN/promiscous network switch port and identify the communication between the communicating entities(Admin,Client-1 and Client-2)**

The below image shows that the communication happens from client to server and it also show the message that has been transfered.

![messaage wrkshrk](https://github.com/aakashraajkumar/Socket-programming/assets/73184652/55deb53e-f5a4-4561-9b95-664bfe2c7b68)

**PART 2**
 The client machines(client1 or client2) and Admin machines are installed in different VMs or same. All the machines are interconnected through a network switch with different IP address. The Admin runs a program that generates 2048-bit RSA public and private keys for a client that wants to communicate.
Admin 2048-bit RSA public and private keys for client 1 - client2. The private keys are distributed to client machines, and public keys are stored in a structure in the admin machine.When client1 wants to send a message to client-2, it encrypts the message with public key of client-2.Cllient-2 decrypts the message with its private key.A similar communication pattern from client-2 to client-1 needs to be maintained.
RSA two way communication between 2 clients.

**SERVER.PY**

![server py](https://github.com/aakashraajkumar/Socket-programming/assets/73184652/a881421e-c951-4ffe-b1d5-6a4e6af69349)

**CLIENT.PY**

![clientwenc](https://github.com/aakashraajkumar/Socket-programming/assets/73184652/17b3e47c-14ca-49de-bfb3-916ddc1de7e4)

**OUTPUT**

![server connection new](https://github.com/aakashraajkumar/Socket-programming/assets/73184652/657f5ffe-6bbd-485f-803f-f08283e86ffb)

![client message new](https://github.com/aakashraajkumar/Socket-programming/assets/73184652/0c6c4b03-12ee-42b6-8b4e-6959e408d22e)

![client2 message](https://github.com/aakashraajkumar/Socket-programming/assets/73184652/7e110367-eaea-4031-88ef-eaf080e1c648)


