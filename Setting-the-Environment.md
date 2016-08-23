Setup process is following:<br>
Let's say you have a folder "work" in the root of your file system. You can select it with command - cd /work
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
