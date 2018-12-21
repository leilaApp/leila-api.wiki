# Welcome! Here is a build guide...

1. Install go and setup the correct folder structure following this :      `https://www.ardanlabs.com/blog/2016/05/installing-go-and-your-workspace.html`
2. Fork the repo by following the instructions here `https://help.github.com/articles/fork-a-repo/`
3. Install Mongodb `https://docs.mongodb.com/v3.2/administration/install-on-linux/`
4. Download Robo 3T `https://robomongo.org` and create a new database.
5. In GoLand edit your run configuration. `Look below`
7. Run your mongo db.
8. Run the GoLand project.

## **Run Configuration**

You can follow the following tutorial:
`https://www.jetbrains.com/help/idea/creating-and-editing-run-debug-configurations.html`

### Environment Variables
  
  `LEILAAPI_DBHOST=mongodb://localhost:27017;LEILAAPI_DBUSERNAME=[YOUR DB USERNAME];LEILAAPI_DBPASSWORD=[YOUR DB PASSWORD];LEILAAPI_TIMEOUT=10s;`
   
    
Your ide dialog for run configuration should look like this:

[[https://github.com/leilaApp/utilities/blob/master/Screen%20Shot%202018-12-21%20at%208.01.41%20AM.png]]

   

