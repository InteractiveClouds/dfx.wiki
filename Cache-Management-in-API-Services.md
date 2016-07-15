Cache management in API Services let's you define how a DreamFace API Service will cache the result of its related API call.
<p>The main idea of using cache - is storing responses from API services. When you know if response constant or changes not very often you can cache it. In the API Service Object you can select API Route URL and in settings you can set cache type - "none(by default)", "user" or "tenant".</p>
<ul>
 <li> "none" mean - not using cache.</li> 
 <li> "user" mean - using cache only for current user.</li>
 <li> "tenant" mean - using cache for all user of current tenant.</li>
</ul>
<p>For example you have 2 users - "admin" and "developer". You logged as "admin" and create  API Service Object with API Route URL "test". Then in setting you have been set "cache type" - > "tenant". Then you have been execute API Route URL and see the result and in the same time result have been saved in cache and all future execution of API Route URL "test" will read response from cache and not from request. And if you will log in as "test" you can execute API Route URL "test" and data will come from cache too.</p>
 You can use cache also in script of view like:<br><br>
`dfxApiServices.get( $scope, 'test', {}, {"cache":"user"})`

 If you want to set cache time expiry you can add "cacheTimeExpiry" in seconds. For example:<br><br>
`dfxApiServices.get( $scope, 'test', {}, {"cache":"tenant", "cacheTimeExpiry" : 30});`

if you don't set last parameter - will use cache determined in settings of API Route URL "test".

You can clear cache in settings of API Route URL. You have two options - clear tenant cache or clear user cache. Also you can clear cache in view script like:<br>
     <pre>
     var obj = {
      "application" : "newApp",
      "type" : "tenant",
      "name" : "cnn"
    }
    dfxApiServices.clearCache( obj ).then(function(){
    	console.log("Clear!");
    })
    </pre>