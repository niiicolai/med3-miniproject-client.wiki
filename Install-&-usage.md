## Installing the Client

1. Download the [latest release](https://github.com/niiicolai/med3-miniproject-client/releases/tag/v0.1-alpha) of Client.jar.
2. The Client.jar file should be placed in a folder on your desktop together with the Server.
3. Make sure that java is installed since not having it installed could cause some problems.
4. Open the start menu. type in "cmd" and press enter.
5. In the cmd type in "java -jar C:\Users\your_Username_here\Desktop\Name_of_folder_here\Client.jar".
6. The Client is now running. Note that the server needs to be started before the client.
7. Open as many Clients as needed to test the communication between the different clients ([Max 10](https://github.com/niiicolai/med3-miniproject-server/blob/main/Miniproject/src/org/example/server/NetworkService.java#L12)).

## Usage
When first starting the client you are asked to type in your name, host, and port.
1. Type in the name you want to represent you when chatting with the other clients.
2. Type in the host. In this case, you should type in "localhost" otherwise it won't work.
3. Type in the port. The port should be typed in with four numbers. Remember that if two clients have different ports they won't be able to chat. The default port is "6666" so that should be typed in. If another port is needed it will work with that typed in.
4. When the above steps are followed type in "help" and follow the instructions.

## Demo
The client repository contains a demo of the final result.
1. [Open the video at the file location](https://github.com/niiicolai/med3-miniproject-client/blob/main/Demo.mp4)
2. Press the "Download" button to save it as a local file
3. Play it using a video player software

