1. Run the project(docker compose the backend and frontend).
2. Check authentication routes(Logged in and out)
* 2.1 Look at the profile page. If there are any errors, nothing will load. Read the errors and reconfigure auth if it is related to it. For other errors, check the gateway and rerun it/reinstall dependencies.
* 2.2 Check protected routes and adhere to 2.1.
3. Check controller interactions, routes and tests. Check all routes and see if there are any errors, if there are read them and patch accordingly.
* 3.1 Run tests where applicable. Not everything can be unit tested.
4. Check static routes
5. Check dependencies(update if necessary)