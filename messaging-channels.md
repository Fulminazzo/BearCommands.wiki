# How to work with Messaging Channel
If you have been working with Bukkit and BungeeCord/Velocity for a while, you will surely have encountered the term Plugin Messaging Channel.
If you want to know more about this technology and a little bit of history, I will link you to [Spigot article](https://www.spigotmc.org/wiki/bukkit-bungee-plugin-messaging-channel/)
on how Bukkit and BungeeCord implement this, but in synthesis the Messaging Channels are a way with which a Proxy server and a Bukkit server communicate with each other.
What can be done with this communication is up to the user, but if you have experience with socket connections you will realize how powerful this system is.
<br>
However, especially for a newcomer, this might be intimidating, or they can find it difficult to work with certain Java objects (DataStreams).
This is where BearCommands comes in: the plugin offers a custom method to send and receive messages among plugins.
<br>
We will use Bukkit as our Sender and BungeeCord as our Receiver, however do keep in mind that not only Velocity supports everything we are going to talk about, but it is also interchangeable, 
meaning that BungeeCord/Velocity can be the Sender while Bukkit will be the Receiver.

## Getting started: MessagingChannel
To start with sending or receiving data, you first have to register your custom channel.
You can use the [MessagingChannel class](https://github.com/Fulminazzo/BearCommands/blob/master/src/main/java/it/angrybear/Objects/.java)