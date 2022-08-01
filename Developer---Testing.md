# Testing 


## End-to-End Tests with [Cypress](https://www.cypress.io/)

To run the end-to-end tests you have to start the application from the client repository with the command : 

```console
npm start
``` 
Then open a new terminal in your client repository and use the command : 

```console
npx cypress run
``` 

To have a test with headed browser run the command : 
```console
npx cypress run --headed
``` 

To prevent the browser from quitting run the command : 
```console
npx cypress run --headed --no-exit
``` 

To see more options, please visit the [official documentation](https://docs.cypress.io/guides/guides/command-line#Commands) on the Cypress website.

Once the E2E tests are done, you will find a video in the folder /client/cypress/videos

### Testing Playground

I highly recommand using [Testing Playground](https://testing-playground.com/) when coding end-to-end test with cypress. It has a Firefox and Chrome extension so you can have 'good testing practices' and avoid mistakes. On the example below, the suggested query is 

```typescript
screen.getByRole('listitem', {
  name: /project management/i
})
``` 
We should write this in our cypress test as :

```typescript
cy.findByRole('listitem', {
  name: /project management/i
})
``` 

![image](https://user-images.githubusercontent.com/91114817/180399758-a394a778-390e-4407-b8a2-9e7aa3c8a2ab.png)



### Cypress Dashboard


Cypress dashboard can be used to track the results from the tests run by cypress in Github Action or locally.
Here is the link to be added to the dashboard (expires on 19 August 2022) : https://dashboard.cypress.io/invitation/8a5232bc-eeb0-4255-a9e3-bebbfc68cce8

For any request, [send me a mail](mailto:williams.hoarau@ensta-bretagne.org)

#### How to record 

##### Locally
To run the end-to-end tests locally with cypress you need to run the following commands

```command
npx cypress run --record --key 39e6749b-822a-4c03-8157-1c881620f6ef
``` 

Make sure the application is running in an other terminal with the command
```comand
npm start
``` 