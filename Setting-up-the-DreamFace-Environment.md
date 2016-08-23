This page guides you to the different steps to setup your DFX environment (dev/dep)

DFX is working with several folders in which it will store elements such as authentication key, templates, builds, etc. A typical configuration is to dedicate a shared folder containing all required folders. For example, you can create a folder called "work" located in the root of the file system.<br><br>

## Step by Step process

1. Create "/work/src/dfx" folder structure
<pre>
cd /
mkdir work
cd work
mkdir src
cd src
mkdir dfx
cd dfx
</pre>
2. Clone "dfx" from repository (https://github.com/InteractiveClouds/dfx)
<pre>
git clone [git@github.com:InteractiveClouds/dfx.git](git@github.com:InteractiveClouds/dfx.git) .
</pre>
3. Master branch is used for official releases. To work with the latest, switch to "dev" branch, then npm install dependencies and run grunt tasks
<pre>
git checkout dev
npm install
grunt build
</pre>
4. Create "/work/tmp" folder and then "tmp","temp","deploy","resources","app_builds" and "app_fsdb" as sub-folders
<pre>
cd /work
mkdir tmp
cd tmp
mkdir tmp
mkdir temp
mkdir deploy
mkdir resources
mkdir app_builds
mkdir app_fsdb
</pre>
5. Create "/work/run_scripts" folder.
<pre>
cd /work
mkdir run_scripts
</pre>
6. To setup the development and the deployment environments using the same codebase, create "run_dev.js" and "run_dep.js" in the newly created "/work/run_scripts" folder:
<pre>
cd /work/run_scripts
touch run_dev.js
touch run_dep.js
</pre>
**with following content for "run_dev.js"**
<pre>
var dfx = require('../src/dfx');
dfx.init({
    studio_version: 3,
    edition: 'development',
    storage: 'mongod',
    deployment_server_host: '127.0.0.1',
    deployment_server_port: 3300,
    external_server_host: '127.0.0.1',
    external_server_port:  3000,
    server_port: 3000,
    resources_development_path: '/work/tmp/resources',
    auth_conf_path : '/work/tmp/.auth.conf',
    tempDirForTemplates : '/work/tmp/temp',
    tempDir : '/work/tmp/tmp',
    app_build_path: '/work/tmp/app_builds',
    enableGracefulShutdown : false
}).start()
</pre>
**with following content for run_dep.js**
<pre>
var dfx = require('../src/dfx');
dfx.init({
        auth_conf_path : '/work/tmp/.auth.conf',
        tempDir : '/work/tmp/tmp',
        deploy_path: '/work/tmp/deploy',
        fsdb_path: '/work/tmp/app_fsdb',
        edition: 'deployment',
        storage: 'file',
        server_host: '127.0.0.1',
        server_port: 3300,
        enableGracefulShutdown : false
    }).start();
</pre>
7. Run DFX development/deployment
**Run the development server with the following command**
<pre>
node /work/run_scripts/run_dev.js
</pre> 
**then you can run deployment with command**
<pre>
node /work/run_scripts/run_dep.js
</pre>

See Also: [Setting up DreamFace Compiler](https://github.com/InteractiveClouds/dfc/wiki/Setting-up-the-DreamFace-Compiler)