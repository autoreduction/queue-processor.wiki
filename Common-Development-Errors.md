#### Idea
This page is for any error you have seen more than a couple of times, as this is a sign that other people working on the project, will at some point also encounter it, at which point, you can link them to this page for the fix.


### ValueError: You have multiple authentication backends configured and therefore must provide the `backend` argument or set the `backend` attribute on the user.

Context: after starting the webapp
Fix: The app in development  mode requires a super-user. To install one run `
autoreduce-webapp-manage loaddata super_user_fixture`

----

### There's nothing at http://localhost:7900
You need to manually port forward 7900 in VSCode.

----

### I don't see the browser after going to http://localhost:7900
Check that `WebApp/autoreduce_webapp/selenium_tests/config.json` is set to `"run_headless": false`. This should not be committed or it will break the unit tests.

----

### Every 2nd/3rd/etc run shows up in queue processor output
Check the output of `docker ps` - you may have some stray queue processor consumers connected that are processing the message before the one you are debugging gets to. ActiveMQ goes around in a round-robin style so you may be seeing every 2nd/3rd/etc runs depending on how many leftover consumers there are.

----

### Port #### is already being used / not free
The debugging uses 2 ports:
- 5678 for the queue processor
- 5679 for the web app

If the container for either of those has not been killed properly it will not free the port. In this case just manually `docker kill` the one that is taken.
