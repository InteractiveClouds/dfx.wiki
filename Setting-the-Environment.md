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
4) You need to create "tmp" folder and "tmp","temp","deploy","resources","app_builds" and "app_fsdb" folders inside.
<br>
<pre>
cd /work/src/dfx<br>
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
