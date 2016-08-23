Setup process is following:<br>
Let's say we want to install dfx to "work" folder in the root of file system.
1) You need to create "/work/src/dfx" folder structure.
<br>
<pre>
cd /<br>
mkdir work<br>
cd work<br>
mkdir src<br>
cd src<br>
mkdir dfx<br>
cd dfx<br>
</pre>
<br>
2) You should to clone "dfx" from repository (https://github.com/InteractiveClouds/dfx)
<br>
<pre>
git clone git@github.com:InteractiveClouds/dfx.git .
</pre>
<br>
3) You should to switch to "dev" branch, install node_modules and run grunt tasks.
<br>
<pre>
git checkout dev<br>
npm install<br>
grunt build<br>
</pre>
<br>
4) You need to create "/work/tmp" folder and "tmp","temp","deploy","resources","app_builds" and "app_fsdb" folders inside.
<br>
<pre>
cd /work<br>
mkdir tmp<br>
cd tmp<br>
mkdir tmp<br>
mkdir temp<br>
mkdir deploy<br>
mkdir resources<br>
mkdir app_builds<br>
mkdir app_fsdb<br>
</pre>
<br>
5) You need to create "/work/run_scripts" folder.
<br>
<pre>
cd /work<br>
mkdir run_scripts<br>
</pre>
<br>
6) You need to create two files "run_dev.js" and "run_dep.js" and put it to "/work/run_scripts" folder:
<br>
<pre>
cd /work/run_scripts<br>
touch run_dev.js<br>
touch run_dep.js<br>
</pre>
<br>

with following content of "run_dev.js"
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
with following content of run_dep.js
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
7) Finally you can run development with command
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


 
