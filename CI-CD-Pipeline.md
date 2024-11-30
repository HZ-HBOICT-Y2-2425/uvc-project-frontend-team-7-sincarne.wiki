# Introduction
To insure smooth release and development our project utilizes strict development pipeline. We are utilizing GitHub own `GitHub Actions` for smooth experiences and `Heroku` as our deployment target.

# Step by step walk-through

1. Test build on 3 different node versions (18.x, 20.x 22.x)
   This is to ensure potential backwards compatibility if needs be.

2. Run `npm ci` which installs project with a clean slate

3. Run `npm build` to build the project

4. Run `npm test` to execute all the Jest tests

5. Run `npx eslint` to check for any linter's errors ( we used customized eslint config that you can find [here](https://github.com/HZ-HBOICT-Y2-2425/uvc-project-frontend-team-7-sincarne/blob/main/eslint.config.js)

_If all of those run without errors and the push was made to `release` branch we are going to move to the deployment part_


***
## Deployment
1. Login to heroku

2. Build Docker image

3. Push docker image to heroku

4. release heroku 

--- 

## Visualization of the whole process with UML sequence diagram

![image](https://github.com/user-attachments/assets/a7d94d7c-35c2-406e-8037-46edc9cb086e)





