## Developer Guide
Bassa is an n-tier application that can serve users through dedicated Web, Android, and iOS clients. 
### Architecture
<br>

![Bassa Architecture](https://b.imge.to/2019/07/28/kNdAC.png)

<br>

**Components**
* Bassa API server is implemented as a [flask-socketio](https://flask-socketio.readthedocs.io/en/latest/) server written in Python.
* Bassa web client is implemented using Angular written in JavaScript. (*Moving to create-react-app very soon*)
* Bassa [Android and iOS mobile clients](https://github.com/scorelab/Bassa-mobile) are implemented using react native written in JavaScript.
* Bassa uses MySQL 5.X as the database server.
* Bassa uses [Aria2c RPC server](https://aria2.github.io/) to download files.
* Bassa can be used with [Minio](https://github.com/minio/minio) file storage server as a file system and also for storing files to Amazon S3 cloud storage.

### Bassa File Management System
You can look into the permission-based file management system used in Bassa [here](https://github.com/scorelab/Bassa/wiki/File-Management-System)
### Server end-points
You can look into the Bassa API server end-points which are compiled [here](https://github.com/scorelab/Bassa/wiki/URL-Endpoints)

### Installation Guide

You can look at our [Wiki page](https://github.com/scorelab/Bassa/wiki/Bassa:-Installation-Guide) for the installation guide.

### Running Tests

### API Tests
* Make sure the python server is working and you have an open connection to the database.
* Open the python console in your terminal by running the command `python3`.
* In the console that opens, import the test files, like so:

```
 from tests.Bassa_endpoint_test import *
 from tests.login_test import *
```

### UI Tests

```
cd ui
npm test OR yarn test
```

### Troubleshooting
In case if you are stuck up with any issues during the setup or usage, look into the [troubleshooting](https://github.com/scorelab/Bassa/issues/375) list for help or file a new issue on the project repository.

### other resources
 - [Youtube](https://www.youtube.com/watch?v=96dD3AqTnPw) by Padam Chopra
 - [Google Drive](https://drive.google.com/file/d/1Rw5xC0rnFOakCkrJSoN_F_Bep2OI_3Tg/view)  by Moses Paul

### git best practices 
[Here](https://github.com/scorelab/Bassa/wiki/Git-Best-Practices-Guide) are the some best practices that can be followed while working on this project.

### Using Prettier
Prettier is an amazing tool for making codes look pretty. You can set up Prettier on your favorite IDE, check the below links.

- [Sublime Text Plugin](https://github.com/jonlabelle/SublimeJsPrettier)
- [Atom Plugin](https://github.com/prettier/prettier-atom)

Find more plugins [here](https://github.com/prettier/prettier#editor-integration)