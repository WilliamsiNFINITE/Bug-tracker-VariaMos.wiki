# VariaMos Bug Tracker Tests

VariaMos is a tool that is continuously and incrementally built through research results into a single tool that allows engineering and simulation of systems and families of systems (Self-Adaptive).

VariaMos can be used in different roles:

- Product line designer: The primary function is creating product lines and using the languages to create models.
- Language developer: The primary function is to create, modify or extend the capability of the languages.
- Core developer: The primary function is to create, modify or extend the core capabilities.

This wiki shows how to setup the developping environment to be able in particular to run the different tests for the bug tracker.

## Setup

### Prerequisite

You need to have the following installed :

- [Git](https://git-scm.com/) 
- [Node.js](https://nodejs.org/en/)
- [PostgreSQL](https://www.postgresql.org/)

### Clone directory

You can clone this repository in the directory you want to make the installation with this command in the terminal:
```console
git clone https://github.com/WilliamsiNFINITE/VariaMosPLE.git
```

### Install dependencies

To install the dependencies and finish the setup you can visit [this page](https://github.com/SamNzo/Bug-tracker-VariaMos#variamos-bug-tracker--pern-typescript-)


## End-to-End Tests with [Cypress](https://www.cypress.io/)

### Prerequisite

The test in the developping environment is currently using an admin profile that has to be created locally. To do so, you can start the server, then the client as it is explained in the [readme](https://github.com/SamNzo/Bug-tracker-VariaMos#variamos-bug-tracker--pern-typescript-). 
Then you should sign up with the following credentials : 
- Username : 'username2'
- Password : 'password'
- Email : 'email@email.com' (any valid email will do the work)
Finally, the user account you just created should be upgraded to admin. 
I recommand using pgAdmin to do so. The following link will provide a video to help you :


### Launch the tests

To run the end-to-end tests you have to start the server from its repository with the command :

```console
npm run dev
```

More over, you need to start the application from the client repository with the command : 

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