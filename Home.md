Welcome to the geode wiki!

# Geode

## Description

Geode is a Java network library that's make network programming easyier.
It provides a way to the programmer to only focus itself on the buisness logic of his network application.

This library provides:
1. make protocols over TCP
2. make protocols over UDP
3. use MQTT protocol

## Quick start
The main purpose of Geode is to build TCP applications very quickly.
Here is an example of the main funcitonnalities of TCP side of the library.

This example consists of exchange information between a client and a server.

Protocol:
1. client send a message to the server
2. server send to the client the received message in uppercase format

Code:

> Client:
> configuration file:
> clients:
>   myClient:
>     host: 0.0.0.0
>     port: 50000
>     protocol: com.clients.ClientProtocol

client protocol class:
@Protocol("uppercase-protocol")
class ClientProtocol
{
	@Control
	public void obtain_upperase_success(String message)
	{
		System.out.println("uppercase message: " + message);
	}
}

main client:

class MainClient
{
	public void main(String[] args)
	{
		Geode geode = new Geode();
		geode.init("client.yml");
		ClientProtocolHandler handler = geode.launchClient("myClient").getHandlerSafe();

		handler.send(GeodeQuery.simple("obtain_upperase").pack("client message"));
	}
}


server configuration file:
servers:
  myServer:
    host: 0.0.0.0
    port: 50000
    backlog: 5
    protocols: 
        - com.servers.ServerProtocol


server protocol class:
@Protocol("uppercase-protocol")
class ServerProtocol
{
	@Control
	public GeodeQuery obtain_upperase(String message)
	{
		return GeodeQuery.success("obtain_upperase").pack(message.toUppercase());
	}
}


main server:
class MainServer
{
	public void main(String[] args)
	{
		Geode geode = new Geode();
		geode.init("server.yml");
		geode.launchServer("myServer");
	}
}