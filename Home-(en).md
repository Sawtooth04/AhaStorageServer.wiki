## About the storage server
Aha Storage Server is a chunk storage server of the Aha Storage System.

## System dependencies
The following servers are required for the operation of the central server and the entire storage system:
1. Central Server [central server] (https://github.com/Sawtooth04/AhaCentralServer);
1. The server to deploy (for example, Tomcat).

## Configuration
The configuration of the storage server is performed by editing the application.properties file.
The following options are available:
- server.port - the port that will be listened to by the central server;
- logging.level.org.springframework.web.* - Spring logging level;
- cors.allowed-origins - sources from which requests will be processed (the address of the central server must be specified here);
- sys.chunk.folder - the directory where chunks will be saved;
- sys.chunk.folder.max-size - the maximum size of the stored data in bytes;
- sys.chunk.sync.max-threads-count - the maximum number of threads in the pool (used, for example, when synchronizing chunks);
> [!IMPORTANT]
> There are other parameters in the configuration file, but changing them may cause the system to malfunction. Changing them is not recommended.

An example of a ready-made configuration file can be found directly in the project.

## Synchronization of chunks
When the server starts, the chunks will be forcibly synchronized. This is necessary to support data availability during intermittent operation of storage servers.
> [!IMPORTANT]
> If the storage server shuts down automatically after startup, it means that there is an error when synchronizing chunks. The most likely reason is the unavailability of the central server for the storage server. Check whether the central server is running and whether it is correctly specified in the configuration.