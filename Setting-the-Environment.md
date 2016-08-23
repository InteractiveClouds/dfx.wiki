DFX's settings are required to setup your environment (dev/dep):<br>
DFX is working with several folders in which it will store elements such as authentication key, templates, builds, etc. A typical configuration is to dedicate a shared folder containing all required folders. For example, you can create a folder called "work" located in the root of the file system.<br><br>
1) Create "/work/src/dfx" folder structure
<br>
<pre>
cd /
mkdir work
cd work
mkdir src
cd src
mkdir dfx
cd dfx
</pre>
<br>
2) Clone "dfx" from repository (https://github.com/InteractiveClouds/dfx)
<br>
<pre>
git clone git@github.com:InteractiveClouds/dfx.git .
</pre>
<br>
3) Master branch is used for official releases. To work with the latest, switch to "dev" branch, then npm install dependencies and run grunt tasks
<br>
<pre>
git checkout dev
npm install
grunt build
</pre>
<br>
4) Create "/work/tmp" folder and then "tmp","temp","deploy","resources","app_builds" and "app_fsdb" as sub-folders
<br>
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
<br>
5) Create "/work/run_scripts" folder.
<br>
<pre>
cd /work
mkdir run_scripts
</pre>
<br>
6) To setup the development and the deployment environments using the same codebase, create "run_dev.js" and "run_dep.js" in the newly created "/work/run_scripts" folder:
<br>
<pre>
cd /work/run_scripts
touch run_dev.js
touch run_dep.js
</pre>
<br>

with following content for "run_dev.js"
<br>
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
<br>
with following content for run_dep.js
<br>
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
<br>
7) Run DFX development/deployment
Run the development server with the following command
<br>
<pre>
node /work/run_scripts/run_dev.js
</pre>
<br> 

then you can run deployment with command
<br>
<pre>
node /work/run_scripts/run_dep.js
</pre>
<br> 


 
